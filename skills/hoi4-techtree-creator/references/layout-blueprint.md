# Layout Blueprint 契約

Layout blueprint は HOI4 の技術定義そのものではなく、意味グラフと GUI 座標の間に置くレビュー可能な中間表現である。
正典はLayout XML v2とし、`HOI4 input → canonical Layout XML → decoded tree → renderer/lint/SVG/compare`を必須経路にする。
JSONは同じschemaの互換入力・review表現に限る。抽出直後のmemory objectをXML再読込前に検証や描画へ渡さない。

## 最小 schema

トップレベルは次のキーを持つ。現在の`schema_version`は`2`で、ID は対象 project 内で一意にする。

```text
schema_version: integer
id: string
folder_id: string
flow: "horizontal" | "vertical"
gridboxes: GridBox[]
lanes: Lane[]
templates: Template[]
nodes: Node[]
edges: Edge[]
budgets: object（任意）
```

各要素の意味は次のとおり。

| 要素 | 必須フィールド | 意味 |
|---|---|---|
| GridBox | `id`, `name`, `format`, `origin {x,y}`, `slot {width,height}` | GUI の配置原点、格子間隔、座標 transform の契約 |
| GridBox（任意） | `visibility_group` | 同時表示面。省略時は `default`。group ごとに重複・交差・密度を独立判定 |
| Lane | `id`, `order` | 意味レーンの表示順。画面上の軸とは別に管理する |
| Template | `id`, `slots[]` | GUI template と、各subtechnology slotの相対`position`/`size`を一度だけ保持する |
| Node | `id`, `label`, `gridbox`, `rank`, `lane`, `start_year`, `width`, `height`, `template` | 技術の意味上の位置と実 template の AABB |
| Node（任意） | `position {x,y}` または `local`、`offset {x,y}`（別名 `aabb_offset`）、`visibility_group`、`visibility_condition`、`subtech_bindings`、`allow` | template の位置を保った local 座標、AABB の pixel オフセット、表示面・条件、座標を持たないsubtechnology relation、意図した lint 例外 |
| Edge | `source`, `target` | semantic または visual な接続の端点 |
| Edge（任意） | `visual`, `allow_backward`, `route_verified`（別名 `route_check`） | 画面に線を描くか、年代順の逆向きを承認するか、実 route を確認済みか |
| budgets | 任意の数値キー | canvas、長い edge、fan-out、scroll など project 固有の上限 |

`label` はレビュー用の人間向け文字列で、既存 localisation key の代わりにはしない。`template` は実 GUI で選んだ
テンプレート契約を指す名前であり、コピーした GUI 断片を意味しない。実行可能な架空例は
[assets/layout-blueprint.example.layout.xml](../assets/layout-blueprint.example.layout.xml) にある。JSON互換例も同じassetsに併記する。

`visibility_condition` は source の表示条件を正規化して保持する補助情報である。`inspect` は条件から
`visibility_group` を発明せず、すべての node を `default` 面へ置いてから条件を pairwise に検査する。
相互排他として扱えるのは、同じ DLC predicate の正条件と、その NOT 補条件の組だけである。異なる DLC predicate
同士、無条件と条件付き、条件の組合せを読み切れない場合は同時表示として hard check し、条件だけを理由に衝突を
隠さない。手作業で複数の `visibility_group` を付けた blueprint は、表示面の分離を確認したうえで
`visibility_group_separation_assumed` exception として記録する。`inspect` はこの exception を作らない。

## 座標変換

`origin = (origin_x, origin_y)`、`slot = (slot_w, slot_h)`、技術の local position を `(local_x, local_y)` とする。

### `LEFT`

調査した GUI の挙動に合わせ、軸を次のように変換する。

```text
screen_x = origin_x + local_y * slot_w
screen_y = origin_y + local_x * slot_h
```

技術定義の `folder.position = { x = ... y = ... }` を見た目の x/y と直結させない。lane と rank を local 軸へ
割り当てる表を先に作り、実 AABB を加えてから衝突を判定する。

`position` は template に渡す local 原点として保持し、`offset`（別名 `aabb_offset`、省略時 `{x: 0, y: 0}`）は
template の描画原点から実矩形の左上までの pixel 差分として記録する。したがって、`anchor = local_to_pixel(position)` の
とき、AABB は `(anchor.x + offset.x, anchor.y + offset.y, width, height)` で求める。offset のために元の template
position を書き換えたり、カードを slot 中央へ推測移動したりしない。

### `UP` / `UPPER_LEFT`

通常軸として扱う。

```text
screen_x = origin_x + local_x * slot_w
screen_y = origin_y + local_y * slot_h
```

ただし anchor、alignment、container の position は GUI の実測値を優先する。`UPPER_LEFT` の名称だけから余白や
カード中心を推測しない。

## 実 AABB と template

衝突、キャンバス、スクロールを判定する矩形は、アイコンの大きさではなく GUI template の外形で求める。観測した
代表的な外形には小型 72×72、通常 183×84 / 204×72、sub slot 35×26 のような差があるが、これらは既定値ではない。
対象 GUI の `size`、text box、bonus、sub slot、anchor を読み、template ごとの AABB 表を作る。

- small-template は小型アイコン用の別契約として登録する。バニラで観測される最大 2 px の small-template の slot 外周
  bleed は既定の `slot_overflow` にしない。それを超える突出は実 AABB として計測し、理由を添えて warning とする。
- subtechnology bindingはnode内で`child_id`、`slot_name`、`order`だけを持つ。`position`、`size`、`x/y`、`offset`、
  `rank/lane`、`gridbox`を含めてはならない。slot geometryは参照先top-level `Template.slots`だけが持ち、絶対矩形を
  `parent.rect + template.slots[slot_name].position`からruntime派生する。子IDをprimary `nodes`へ重複登録してもならない。
  親カードとの包含だけは構造上の正常状態として
  除外し、兄弟sub slot、別node、visual edgeとの交差はhard検査する。親外への張り出しはsoft warningへ記録しつつ、
  canvas/density/scroll外接範囲へ含める。
- text が折り返す言語では最大幅・最大高を採用し、短い英語だけで矩形を決めない。
- background sprite の余白や center position も click target の一部として扱う。
- 70 px は一部 gridbox の slot 観測値にすぎず、全 tree のカード幅・高さとして固定しない。

## semantic edge と visual edge

`edges` は二層の関係を混同しない。

- semantic edge: 技術 A の完了が技術 B の前提になる実際の unlock 関係。
- visual edge: 画面上に線を描いて読みやすくする関係。意味 edge と同じでない場合は `visual: false` または別表示として記録する。
- `allow_backward`: 年代レールと異なる向きが意味上必要な場合だけ true にし、理由を review 表に残す。
- `route_verified`（別名 `route_check`、既定 `true`）: visual edge の実 GUI route を確認済みなら true とする。false は
  adapter が作る近似 polyline であり、意味 edge としては保持するが、SVG では破線にして route 未検証 warning へ集約し、
  hard な crossing / edge-node intersection の対象から外す。実 route を確認できた新規案で false を残さない。
- 条件付き route の共存判定は AABB だけの特則ではない。`route_verified: true` の edge-edge crossing と
  edge-node intersection も、比較する visual edge/node の endpoint に付いた `visibility_condition` を pairwise に調べる。
  同一 DLC predicate の正条件と `NOT` 補条件が endpoint ペアにある場合だけ、その2経路は非共存として当該 hard finding を
  除外する。異なる DLC、無条件と条件付き、複合・不明条件は非共存を証明できないため、除外せず hard のまま残す。
- 実 route の midpoint は renderer の format 契約に合わせて算出する。`LEFT` はlocal xがscreen yへ写るため
  source のbottom portからtargetのtop portへ縦に結び、`mid_y = (source.bottom + target.top) / 2` とする。
  `UP`/`UPPER_LEFT` はsourceのright/left portからtargetのleft/right portへ横に結び、
  `mid_x = (source side + target side) / 2` とする。いずれも `offset` を含む実 AABB の端を使い、カード中心だけから手作業で
  route を引かない。
- `visibility_group`: GridBox の同時表示面。省略時は `default` とし、同じ group 内だけで AABB overlap、visual edge
  crossing、edge-node intersection、density を計算する。異なる group は別 overlay としてそれぞれ独立に判定し、同じ
  origin でも重複を混算しない。異なる group を結ぶ visual edge は意味 graph に残すが、group をまたぐ交差判定から除外する。
- branch/merge の中心は lane order の平均だけで確定しない。gridbox `format` と node の `offset` を適用した実 AABB の
  pixel 中心でも、分岐元/合流先と子/親群の直交軸中心が一致することを確認する。template 高が異なる場合は、意味 lane や
  `position` を改変せず、実測した `offset` で描画原点との差を表す。pixel lane軸はflow単独で決めず、horizontalではlocal y、
  verticalではlocal xを選んだ後にgridbox formatでscreen軸へ写す。したがってhorizontal+LEFTのlaneはscreen xであり、
  screen yを比較するとrank進行をbranchずれと誤判定する。
- `overlay`: 同時表示されない category/DLC/gridbox の表示層。別 view の線とカードを同一の重複計算へ入れない。
- `ignore_for_layout`: source の意味 edge は保持したまま、visual edge と gridbox seed/rank/layout topology から除外する指定。
  これは実機の表示条件を保証しないため、runtime 表示は未確認として review 表へ残す。editor が専用 flag を持たない場合は
  companion review 表に ID と理由を明示し、単に見落とした状態にしない。
- `small-template`: 通常カードと異なる AABB を持つため、同一 lane の間隔計算から分離する。
- 通常techの`template`は`enable_equipments` blockの存在から決定する。blockあり（空でも）は`_item`、未定義は
  `_small_item`であり、gridbox `slot`との寸法近似で選ばない。`slot`はanchor間pitchとしてのみ使う。
- `subtech_bindings`: 子ID・template slot名・順序だけを持つ意味binding。rendererはtemplate geometryから親itemのchild矩形を派生し、親nodeへ面積を丸め込まず、slotごとの衝突と張り出しを追跡する。

同一 source から複数 target へ向かう、または複数 source から同一 target へ入る共通 stub は、正当な T 字 branch/merge として
扱う。共有 port 付近の共通線を crossing と数えない一方、fan-out 後の枝の再交差、非incident node への接触、別 edge の bend
endpoint 接触は hard error とする。共通 stub は短い中央幹として使い、交差を隠すための allow 例外にはしない。

自分自身を source と target に持つ edge は、例外を作らず hard error とする。意味上の循環が必要に見える場合も、
研究順序と視覚線を再設計してから記録する。

## 同じ origin の扱い

同一 folder の複数 gridbox が同じ origin を持つことは、DLC/category の切替や独立 view では正常になり得る。
判定順は次のとおり。

1. その gridbox が同時表示されるかを GUI の container/visibility から確認する。
2. 同時表示される場合だけ、実 AABB と visual edge の overlap を hard check する。
3. 同時表示されない場合は `visibility_group`、切替条件、スクロール範囲を記録し、group ごとの別レイヤーとして soft 比較する。
4. 原点共有を「衝突を無視する」理由にしない。表示契約が読めない場合は保存せず問い合わせる。

## 複数treeの同時表示

異なるfolder/treeのblueprintは、それぞれのlocal gridbox原点だけではcontainer間のscreen位置を確定できない。
同じ画面へ同時表示するtreeはview manifestへ次を必須指定する。

- `id`: tree instanceのnamespace。
- `blueprint`: 参照するproposal JSON。manifestからの相対pathを許可する。
- `offset {x,y}`: container間の実測screen offset。未指定値を0と推測しない。
- `include_visibility_group`: そのblueprintから表示するlocal面。存在しないgroupはhard停止する。
- `visibility_group`: view全体での同時表示surface。同じ値だけを横断検査する。

同じsurfaceではnode-nodeだけでなくsubtech-node、subtech-subtech、edge-node、edge-subtech、edge-edgeを横断し、
`cross_tree_*` codeで報告する。異なるsurfaceは`view_visibility_group_separation_assumed` exceptionとして根拠を残す。
合成blueprintはIDをinstanceごとにnamespace化したreview artifactであり、元blueprintやHOI4 sourceへの書戻し入力にしない。

## gridbox の割当根拠

tech ID と `<tech.id>_tree` のような seed が source から直接対応するときだけ、gridbox の割当を確定値として記録する。
seed が無く座標・path・container の対応から割り当てを推定する場合は、`gridbox_assignment_inferred` warning として
推定方法、対象 node、件数を report へ出す。複数候補または配置先なしは hard error とし、推定値を canonical な対応として
書き戻さない。

## 相互排他的 overlay の SVG

`visibility_group` が相互排他的な表示面を表す場合、全 group を一枚に描く無指定の SVG は要素が重なって判読しにくい。
lint の group 分離とは別に、各 group の視覚契約を個別 SVG で確認する。`--svg-visibility-group` は `--svg` と併用し、
schema に存在する group を一つずつ指定する。

```text
python3 <techtree-editor-root>/tools/layout_blueprint.py check blueprint.layout.xml \
  --svg reports/overlay_a.svg --svg-visibility-group overlay_a --fail-on error
python3 <techtree-editor-root>/tools/layout_blueprint.py check blueprint.layout.xml \
  --svg reports/overlay_b.svg --svg-visibility-group overlay_b --fail-on error
```

指定 group の gridbox、node、補助線、同じ group 内の visual edge だけを描く。全 group を一枚に出した結果だけで
判読性を合格にせず、各 group のカード・線・字幕・端部余白を個別に review する。schema に無い group の指定は CLI error とする。

## compare / round-trip の境界

HOI4 の source/CST から再観測できない semantic metadata と、画面へ実際に出る視覚契約を分けて比較する。

- lane の ID/name と絶対 `order` は再観測不能な metadata なので、絶対値を hard mismatch としない。各 blueprint で実際に
  node が参照する lane だけを order 順に並べた ordinal を node ごとに比較し、左右の割当が変わった場合だけ視覚差として扱う。
- `route_verified`（別名 `route_check`）も再観測不能な観測確信度 metadata なので比較対象外とする。proposal の true と inspect の
  false が混在しても hard mismatch にしない。route の向きは source gridbox の `format` 由来（`LEFT` は縦、`UP`/`UPPER_LEFT`
  は横）として独立に比較する。
- hard compare の視覚契約は gridbox の format/origin/slot/`visibility_group`、node の position/gridbox/template/size/offset/
  `visibility_group` と正規化した `visibility_condition`/`subtech_bindings`、template slot geometry、edge の source/target/visual（および年代逆行を明示する
  `allow_backward`）である。
  ここでは template の実 AABB と同時表示 group を正典にする。lane の ordinal は node の左右割当を比較し、ID/name と絶対
  `order` は比較しない。

## hard / soft の分離

### hard correctness（失敗時は統合しない）

- Layout XML v2の必須要素・属性、型、ID 一意性、node/gridbox/lane/template/edge の参照が有効。
- `flow` と gridbox `format` が対応し、座標を有限値として解決できる。
- macro の定義元、folder、GFX、localisation key、path の参照が存在する。
- self-loop、意図しない循環、同時表示カード/subtechnologyのAABB衝突、edge-node/edge-subtechnology intersectionがない。
- subtechnology relationは`child_id/slot_name/order`だけを持ち、slot nameを実templateへ解決でき、template側position/sizeが有限の正数である。fallback座標を捏造しない。
- `visibility_condition` は同じ DLC predicate の正/NOT 補対だけを pairwise 除外とし、それ以外は同時表示として検査する。
- 共通 stub の T 字分岐/合流は許容するが、fan-out 後の枝の再交差や非incident edge/node の接触は hard error とする。
- バニラの `electronics_folder` で実測した14件の実寸 AABB 衝突のように、条件で相互排他を証明できない実寸 AABB 衝突は
  hard error として残す。固有IDではなく監査結果なので、`allow`、`visibility_group`、density の soft 化で隠さず、template、
  position、offset、edge route を再設計してから統合する。
- GUI の clipping、container size、scrollbar の範囲が、カード・線・字幕の外接範囲を覆う。
- 研究をクリックして前提を満たせない、または研究完了後に解禁が欠ける場合がない。

### soft aesthetics / budgets（比較値として報告）

- 占有率、lane 間余白、主幹の連続性、分岐の左右対称性、中央合流の視認性。
- 年代レールの cadence、長い edge の本数、fan-out の大きさ、scroll 回数。
- 各 era/lane のカード密度、字幕との距離、端部の余白、背景帯の階層。
- template 実寸と slot の差。small-template の既定 2 px bleed は `slot_overflow` warning に数えず、それ以上の差だけを理由付きで報告する。
- subtechnology slotの親AABB外への張り出し。張り出し自体はsoftだが、他要素との実衝突はhardのままにする。
- source の seed から直接確定できない gridbox は `gridbox_assignment_inferred` warning として推定根拠と対象を報告する。

project ごとに `max_canvas_width`、`max_canvas_height`、`max_long_edge`、`max_fanout`、`scroll_budget` などの
budget を定める。値を満たすことより、どの意味を守るために超えたかを説明できることを優先する。占有率 0.06〜0.21
は corpus 観測の目安であり、万能な合格点ではない。

## CLI 契約と停止時の手動review

editor に汎用 CLI がある場合、入力と出力を別ファイルにして次の順で実行する。

```text
python3 <techtree-editor-root>/tools/layout_blueprint.py arrange blueprint.layout.xml --output arranged.layout.xml --svg arranged.svg
python3 <techtree-editor-root>/tools/layout_blueprint.py rebase-gridboxes blueprint.layout.xml --output rebased.layout.xml --origin-x 200 --origin-y 120 --slot-width 70 --slot-height 70
python3 <techtree-editor-root>/tools/layout_blueprint.py check arranged.layout.xml --svg arranged.svg --fail-on error
python3 <techtree-editor-root>/tools/layout_blueprint.py check-view layout-view.json --output combined.layout.xml --report-json combined.report.json --svg combined.svg --fail-on error
```

`rebase-gridboxes` はnode/edgeを変えず、全gridboxの絶対原点（`--origin-x/y`）、slot pitch
（`--slot-width/height`）、またはanchor周りの原点scale（`--origin-scale-x/y` と
`--origin-anchor-x/y`）だけを変えたproposalを作る。既存tree全体の疎密・二重origin・共通余白を比較するときに使い、
局所node移動や意味edgeの再設計には使わない。変更optionを一つも指定しない呼出しは拒否する。

`arrange` と `rebase-gridboxes` の入力Layout XMLは読み取り専用の proposal source である。入力と `--output`、`--report-json`、`--svg`（省略時の
既定出力先を含む）のいずれかが同一実体を指す場合、CLI は相対/絶対パス、symlink、既存 hardlink を解決したうえで、
書込み前に `proposal-only violation` として拒否する。拒否時は入力を不変に保ち、他の出力も開始しない。
`--report-json -` の stdout 出力はファイル実体ではないので、この衝突判定の対象外だが、通常の report/SVG は必ず別実体へ出す。
`check-view`はmanifestと参照する全blueprintを入力として保護し、合成JSON/report/SVGによる自己上書きを全書込み前に拒否する。

`arrange` の結果をそのまま既存 tree へ書き戻さない。既存 tree は proposal として compare し、明示承認を受けてから
局所適用する。`check` の出力は hard と soft に分類し、`svg` はカード AABB、semantic/visual edge、lane、年代、
canvas bounds を読める図にする。

入口が存在しない場合は、同じ schema を表計算または手書き座標表で確認し、AABB の交差、edge の交差、scroll 範囲を
手動で記録する。ツールを実行していないのに lint/SVG 済みと表現しない。

## arrange 後の review 順

1. ID 参照と semantic edge を再検証する。
2. gridbox transform 後の screen 座標と template AABB を算出する。
3. lane/rank/年代の読み順、branch depth、合流、余白を SVG で見る。
4. hard を先に直し、soft budget は変更理由を添えて比較する。
5. 対象 Mod の既存 ID・loc・GFX へ安全に結合し、round-trip と実機で再確認する。
