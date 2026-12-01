# GUI テンプレート契約の抽出

この資料は `countrytechtreeview.gui` を対象 Mod から実測し、blueprint が参照する template 契約へ落とす手順である。
固定 GUI コードをコピーする場所ではない。対象の folder、ゲーム版、表示言語、同時表示 group を先に固定する。

## 抽出の入口

```text
rg -n "containerWindowType|name = .*folder|gridboxtype|slotsize|format|drag_scroll|verticalScrollbar|horizontalScrollbar|clipping" <mod-root>/interface/countrytechtreeview.gui
rg -n "techtree_.*(item|small_item)|size =|position =|textureFile|spriteType|sub_technology" <mod-root>/interface/countrytechtreeview.gui
```

同名の folder/template が複数ある場合、folder 名または template 名をアンカーにして前後の括弧を数え、対象 block を
確定する。最初に見つかった `gridboxtype` や `size` だけを全 tree の値にしない。コメント行、無効な旧案、別画面の
同名 template は抽出対象から除き、除外理由を記録する。

## 抽出表

一つの folder につき最低限、次の表を作る。

| 列 | 内容 | 確認方法 |
|---|---|---|
| folder_anchor | folder container の name と開始/終了行 | `name` と括弧の対応 |
| container | position、size、margin、背景、親子関係 | container block を読む |
| scroll | drag、vertical/horizontal scrollbar、wheel factor | 同一 container 内を読む |
| clip | background、era、subtitle、card、edge ごとの clipping | 親子 block を読む |
| gridbox_id | gridbox name | folder/category と照合 |
| origin | gridbox の position x/y | macro を含め定義元まで解決 |
| slot | slotsize width/height | width と height を独立に記録 |
| card_selection | `enable_equipments` blockの存在 | blockあり（空を含む）は`_item`、未定義は`_small_item`。slot寸法で推定しない |
| format | `LEFT`、`UP`、`UPPER_LEFT` 等の原表記 | 座標 transform へ渡す |
| visibility_group | 同時表示面。省略時は `default` | tab、DLC/category、container 条件を確認し、group ごとに重複・交差・densityを分離 |
| visibility_condition | source の表示条件を正規化した値 | 条件から group を発明せず、同じ DLC predicate の正/NOT 補対だけ pairwise 除外 |
| full_template | full card の name、size、template position、AABB offset | item block の実 AABB |
| small_template | small card の name、size、template position、AABB offset | small item block の実 AABB |
| sub_slot | slot name、size、親からの突出 | sub technology block を読む |
| visual_route | path の実測可否 | `route_verified`（別名 `route_check`）を実 route なら true、近似なら false。renderer の exact midpoint を使う |
| text | name/bonus の位置、最大幅/高さ、font、wrap | 全表示言語で確認 |
| icon | sprite name、位置、center/alwaystransparent | GFX 参照を別表へ連携 |
| background | 状態別 sprite と余白 | unavailable/researched 等を分類 |
| tab | folder と tab の結合、位置 | tab block と folder 名を照合 |

## anchor / size / scroll のチェックリスト

### anchor

- [ ] folder、gridbox、template、sub slot の開始/終了 block を行番号付きで固定した。
- [ ] 同名兄弟 block を前後 context で区別した。
- [ ] macro の定義元と評価値を記録した。
- [ ] `LEFT` の軸入れ替え、`UP`/`UPPER_LEFT` の通常軸を個別に確認した。
- [ ] branch/mergeとlane再導出のpixel軸を、flowとformatの組合せ（horizontal+LEFTはscreen x）から選んだ。
- [ ] 同じ origin の gridbox が同時表示か別 overlay かを決めた。
- [ ] 同時表示面を `visibility_group`（省略時 `default`）へ割り当て、異なる group の重複・交差・density を混算しない。
- [ ] `visibility_condition` を正規化して保持し、同じ DLC predicate の正/NOT 補対だけを pairwise 除外した。
- [ ] 条件だけから group 名を作らず、手書きの複数 group は `visibility_group_separation_assumed` exception として根拠を残した。
- [ ] tech→gridbox の exact seed が無い推定は `gridbox_assignment_inferred` warning（方法・node・件数）へ記録した。

### size / AABB

- [ ] full/small の width/height を別々に記録した。
- [ ] text、bonus、icon、design/team marker、sub slot の突出を矩形へ加えた。
- [ ] 各subtechnology relationの`slot_name`を選択template内のslotへ一意に解決し、親AABB左上からのpositionとsizeを独立矩形で記録した。
- [ ] centerposition/anchor と click target の差を確認した。
- [ ] template の `position` を保持し、実 AABB の `offset`（別名 `aabb_offset`）を pixel 差分として記録した。
- [ ] 画像の見た目のサイズではなく template の外形を使った。
- [ ] 言語ごとの折り返し上限を確認した。
- [ ] バニラの small-template に限る最大 2 px の slot 外周 bleed を `slot_overflow` warning として数えていない。
- [ ] 70 px を全 template の既定値にしていない。

### scroll / clipping

- [ ] canvas 外接矩形が container size、margin、両 scrollbar に収まる。
- [ ] clipping が線の端、カード、subtitle、sub slot を切らない。
- [ ] 最左/最右/最上/最下カードへスクロールしてクリックできる。
- [ ] scroll wheel factor や custom scrollbar の ID を無断で変えていない。
- [ ] 背景帯とカードの外接範囲を同じ layer として誤計算していない。

## template 契約への変換

抽出表から blueprint の `gridboxes`、`nodes.width/height/offset`、`nodes.template`、top-level `templates.slots`、
座標を持たない`nodes.subtech_bindings`、`edges.route_verified`、`budgets` を作る。

1. full/small/sub の AABB を名前付きtemplate契約にする。subtechnology binding自身へposition/sizeを複製しない。
2. node ごとに対象 template を選び、width/height は契約から写し、template position と AABB offset を分けて保持する。
3. local 座標を gridbox format で screen 座標へ変換し、`anchor + offset` から AABB を求める。
4. 親nodeと各subtechnology slotのAABB、visual edgeを同じ`visibility_group`単位で検査し、group間の
   overlap/crossing/edge-node/edge-subtechnology/densityを混算しない。親と自身のsubtechnologyの包含だけを正常として除外する。
5. 実 GUI path を取得できた visual edge は `route_verified: true`（別名 `route_check`）とし、近似 route は false と明記する。
   `LEFT` はbottom→topの縦経路と`mid_y`、`UP`/`UPPER_LEFT`はright/left→left/rightの横経路と`mid_x`を使う。
6. `ignore_for_layout` は semantic edge を残し、visual edge と layout topology から除外する。実機表示は未確認として記録する。
7. overlay group は別 canvas として比較し、原点共有を即エラーにしない。
8. GUI へ戻す前に SVG または座標表で字幕・カード・subtechnology・線の重なりを確認する。

要求slotを持つtemplateが無い、slotのposition/sizeを有限値へ解決できない、relationのchildが存在しない場合は、
editorの見た目用fallbackをcanonical geometryとして採用しない。`subtech_slot_unresolved`または
`subtech_child_missing`のhard findingとして止め、対象GUI/sourceを再確認する。

template 名の似たものを置き換えたり、共通化のために既存 GUI block を削除したりしない。差がある場合は別契約として
登録し、どの node がどれを使うかを semantic contract に書く。

`visibility_group` は同時表示される GridBox を同じ値にする（省略時は `default`）。AABB overlap、visual edge crossing、
edge-node intersection、density は同じ group 内だけで計算し、異なる group は切替 overlay として独立に扱う。GUI の
実 path を取得できない visual edge は `route_verified: false`（別名 `route_check`）と記録する。これは adapter の近似
route なので SVG では破線にし、route 未検証 warning として報告するが、hard な crossing/edge-node 検査からは除外する。
`inspect` は `visibility_condition` から group を捏造せず、全 node を `default` として検査する。同じ DLC predicate の
正/NOT 補対以外の条件は同時表示として扱い、条件だけで衝突を隠さない。手書きの複数 group は
`visibility_group_separation_assumed` exception として外部根拠を添える。

`ignore_for_layout` は source の semantic edge を保ったまま visual edge と seed/rank/layout topology から除外する指定である。
静的抽出であり、実機での表示結果は未確認として扱う。バニラ `electronics_folder` で実測した14件の実寸 AABB 衝突は
固有IDではなく監査結果であり、hard として報告する。条件で相互排他を証明できない実寸 AABB 衝突を例外や soft budget へ逃がさず、
template・position・offset・route を修正してから統合する。共通 source/target stub は
T 字 branch/merge として許容するが、fan-out 後の再交差や非incident node 接触は hard error のままにする。

## 新規 folder を追加する場合

- 既存 folder の構造を観測し、container、tab、gridbox、template、scroll の対応を設計する。
- 新しい GFX/localisation key は対象 project の命名規則と license を確認して作る。
- 同時表示される view にのみ canvas/overlap hard check を適用する。
- 複数folder/treeを同じviewに置く場合は、各containerの実測screen offsetと同時表示surfaceをmanifestへ明示し、
  node/subtechnology/edgeを横断検査する。offsetをfolder local originから推測しない。
- 既存 folder の手動配置、ID、表示 key、sprite を上書きしない。
- 追加後は対象 tab の切替、スクロール端、カードクリック、研究完了を実機で確認する。

## 既存 folder の改善提案

自動配置を既存 folder に適用する前に、次の proposal を保存する。

```text
source fingerprint
対象 folder / node ID / edge ID
現行座標と現行 AABB
変更後座標と変更後 AABB
hard 差分（参照・衝突・scroll）
soft 差分（密度・対称・年代 cadence・余白）
想定 diff 件数
```

ユーザーの明示承認後、アンカー付き局所 patch だけを適用する。source に戻すときは未知 key、コメント、行末、
既存 block の順序を保つ。

## 失敗時の切り分け

- カードがずれる: format、origin、slot width/height、anchor を再測定する。
- 線だけ切れる: edge template、clipping、canvas bounds を別々に測る。
- クリックできない: card AABB と overlay の可視性、親 container の clipping を確認する。
- 片方の category が消える: tab/visibility group と同じ origin の gridbox を確認する。
- 画像だけ欠ける: GFX sprite→textureFile→実ファイルを照合する。
- 年代だけ乱れる: macro の定義元、rail の local 軸、subtitle の layer を確認する。

推測で座標、template、macro を埋めず、値の出典が取れない項目は review の停止条件にする。
