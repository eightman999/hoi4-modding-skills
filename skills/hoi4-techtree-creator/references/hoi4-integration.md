# HOI4 研究ツリー統合ガイド

対象 Mod の現行構造を先に読み、blueprint の各 ID を対応する source block へ局所的に結合する。ここで扱うのは
形式と照合の方法であり、特定 Mod のコード断片を貼り付ける手順ではない。

## ファイル責務

| 相対位置 | 確認するもの | blueprint との対応 |
|---|---|---|
| `common/technologies/*.txt` | 技術 ID、`start_year`、解禁、`path`、`folder.name`、`folder.position`、categories | node ID、semantic edge、rank/lane、folder/gridbox、年代、`visibility_condition` |
| `interface/countrytechtreeview.gui` または対象 GUI | folder container、背景、年代帯、字幕、gridbox、template、sub slot、scroll/clipping、tab | gridbox origin/slot/format/`visibility_group`、AABB と `offset`、overlay、canvas budget |
| `interface/**/*.gfx` | sprite 名と textureFile、状態別線・背景・カード | node の GFX 参照、visual edge、階層 |
| `gfx/interface/technologies/**` | 実画像の存在、拡張子、パスの大文字小文字 | GFX の解決とスクリーンショット |
| `localisation/<language>/*.yml` | tech/folder/subtech の表示 key、説明、エンコーディング | label は review 用、表示 key は source のまま保持 |

folder が複数の技術ファイルに分散する場合も、source file と block の両方を記録する。ファイル名からカテゴリを
推測せず、tech の `folder`、GUI の container、gridbox、categories を突き合わせる。

## 1. GUI 契約を抽出する

対象 folder の container を見つけ、次の表を作る。

| 項目 | 記録内容 |
|---|---|
| container | name、position、size、margin、drag_scroll |
| scroll | vertical/horizontal scrollbar、wheel factor、表示可能範囲 |
| clipping | 背景・カード・線・字幕ごとの clipping と親子関係 |
| gridbox | name、origin、slot width/height、format、`visibility_group`（省略時 `default`）、同時表示 group |
| layers | 背景、era band、subtitle、card、edge の描画順 |
| template | full/small の AABB、template position、`offset`（別名 `aabb_offset`）、text、icon、bonus、sub slot の外形 |
| visual route | 実 path の取得可否。実測なら `route_verified: true`（別名 `route_check`）、近似なら false |
| tab | folder と表示切替の結びつき、既存 tab との位置契約 |

`visibility_condition` は技術 source の表示条件を正規化して node に保持する。条件から
`visibility_group` を作らず、`inspect` は全 node を `default` 面へ置く。同じ DLC predicate の正/NOT 補対だけを
pairwise の相互排他として扱い、それ以外は同時表示の hard 検査へ残す。手書きの複数 group は
`visibility_group_separation_assumed` exception として表示面の根拠を別記する。

同じ名前の兄弟 container が並ぶファイルでは、folder name をアンカーにして前後を確認する。単純な正規表現で
「最初の `gridboxtype`」を取らない。コメントアウトされた block は有効 block と別に記録し、配置計算へ入れない。

## 2. tech と blueprint を照合する

1. tech block の ID を node ID と照合する。既存 ID は改名しない。
2. `folder.name` と GUI container を照合し、対応する gridbox を確定する。
   tech ID と `<tech.id>_tree` の exact seed が無く、path・座標 lane・container から推定した場合は
   `gridbox_assignment_inferred` warning（推定方法・対象 node・件数）を出す。候補が一意でない、または配置先がない場合は hard error とする。
3. `folder.position` の macro は定義元を見つけ、実数へ解決できることを確認する。名前だけ似た macro を代用しない。
4. gridbox `format` に従って screen 座標を計算する。`LEFT` は x/y を入れ替え、`UP`/`UPPER_LEFT` は通常軸を使う。
   laneのpixel中心はflowだけで軸を選ばない。horizontal flowのlocal y laneは`LEFT→screen x`・`UP系→screen y`、
   vertical flowのlocal x laneは`LEFT→screen y`・`UP系→screen x`として比較する。異なるpixel軸へ写るgridbox間では
   スカラー平均を作らずlogical laneだけを検査する。
5. template の実 AABB を `anchor + offset` で求める。subtechnology relationは`child_id/slot_name/order`だけを保持し、
   通常techのtemplateは`enable_equipments` blockあり（空blockを含む）なら`_item`、未定義なら`_small_item`を選ぶ。
   `slotsize`は配置pitchでありtemplate選択には使わず、期待するkindが無ければ別kindへ黙ってfallbackせずhard errorにする。
   slot geometryはtop-level templateから親AABB左上基準の独立矩形へ投影する。subtechnology自身の有効な
   `folder.position`、gridbox、座標様fieldはhard errorとし、配置情報として取り込まない。
   同じ `visibility_group` のnode、subtitle、edge、sub slotの交差を確認し、異なるgroupの
   overlap/crossing/edge-node/edge-subtechnology/densityは混算しない。slotを解決できないrelationはhard停止する。
6. `path.leads_to_tech` を semantic edge として記録し、描画上の補助線とは分離する。`ignore_for_layout = yes` は semantic edge を
   残し、visual edge と gridbox seed/rank/layout topology から除外する。実機表示は未確認として記録する。実 GUI path を取得できた
   visual edge は `route_verified: true`（別名 `route_check`）、近似 polyline は false とする。rendererは `LEFT` を
   source bottom→target topの縦経路（`mid_y = (source.bottom + target.top) / 2`）、`UP`/`UPPER_LEFT`を
   source right/left→target left/rightの横経路（`mid_x = (source side + target side) / 2`）として扱う。
7. 年代レール、意味 lane、branch/merge を review し、blueprint の position は承認済み案として扱う。

位置式は [layout-blueprint.md](layout-blueprint.md) にある。技術 block の記述順、コメント、未知 key、macro の表記は、
局所編集で保持する。

## 3. GUI / GFX / localisation の結合

### GUI

- 新規 folder は既存の folder container、tab、gridbox、template の役割を一つずつ対応付ける。
- 既存 folder の再配置は proposal として GUI 差分・blueprint・SVG を並べ、明示承認後に適用する。
- `size` をカード間隔の代わりに使わない。template の AABB と gridbox slot は別の概念である。
- canvas の実外接矩形が container と scrollbar の範囲内に収まるか、両方向で測る。
- 背景→era band→subtitle→card→edge の階層を崩さず、装飾 layer を semantic node として数えない。
- template の `position` は保持し、AABB の `offset`（別名 `aabb_offset`）を足して矩形を求める。バニラ small-template の最大 2 px bleed は
  `slot_overflow` warning にせず、それを超える突出だけを実測値と理由付きで報告する。
- `visibility_group` が異なる view は別 canvas として扱い、同時表示面の検査へ混ぜない。
- 異なるfolder/treeを同じcontainerに表示する場合は、実測container offsetと同時表示surfaceを`check-view` manifestへ明示し、
  node/subtechnology/edgeを横断検査する。folder local座標だけからscreen offsetを推測しない。
- 相互排他的 overlay は無指定の combined SVG だけで判断せず、`check`/`inspect` の `--svg-visibility-group GROUP` で group 別 SVG を出力して
  カード・字幕・線を個別に確認する。条件から group を作らず、手書きの複数 group は `visibility_group_separation_assumed` exception とする。
- バニラ `electronics_folder` で実測した14件の実寸 AABB 衝突は固有IDではなく監査結果として hard error に残し、条件で相互排他を
  証明できない実寸 AABB 衝突を例外や soft budget へ移して統合可にしない。共通 source/target stub は T 字 branch/merge だが、
  fan-out 後の再交差・非incident node 接触は hard error とする。

### GFX と画像

- tech ID と sprite 名、sprite と textureFile、textureFile と実ファイルを三段階で照合する。
- 画像を corpus からコピーせず、既存 project の権利・ライセンス・配布条件を確認して新規作成または許諾済み資産を使う。
- sprite 名、拡張子、相対パスの大文字小文字を保ち、無関係な GFX 定義を整理しない。
- missing texture はカードの配置問題と混同せず、hard error として別報告する。

### localisation

- tech/folder/subtech の既存 key と表示言語を保ち、key の改名・上書き・重複追加を避ける。
- 長い表示名を使う場合は、全対象言語の text box 最大幅・高さを template AABB に反映する。
- 文章を corpus から写さず、意味契約から新しい説明を作る。未翻訳の仮文を完成品として扱わない。

## 4. 安全な差分適用

変更前に対象ファイルの fingerprint、行数、対象 block の開始/終了 anchor を保存する。編集は次の順で行う。

1. blueprint と source の ID、folder、gridbox、GFX、loc を照合する。
2. 変更予定ファイルと対象 block、期待変更件数を列挙する。
3. 局所 patch を作り、未知 key、コメント、空白、改行、既存行が保たれることを diff で確認する。
4. `path` や `folder.position` の数値を機械的一括置換しない。複数の同形 block がある場合は tech ID anchor を使う。
5. preview を保存し、対象外ファイルに差分が無いことを確認してから適用する。
6. 適用後に再 parse、参照チェック、round-trip を行う。外部変更で fingerprint が変わった場合は中止して再読込する。

既存 tree の自動 arrange は保存操作ではなく proposal である。ユーザーが承認した node 範囲だけを適用し、未指定の
folder、手動配置、架空設定を触らない。既存定義の削除や ID のリネームで衝突を隠さない。

## 5. 検証シーケンス

### 静的

- Clausewitz の括弧、キー、macro、tech ID、folder、path、GFX、localisation を parse/check する。
- inputをcanonical Layout XML v2へ直列化して再読込し、node/subtechnology binding/template slot/edge/gridbox/lane の件数と参照を比較する。
- rendererの性能cacheはcanonical XML decode後のinspection/geometryだけを対象にし、lintとsceneでgeometryを二重計算しない。
  model編集・undo・redo後は全cacheを無効化し、古いdecode結果やraw model fallbackを表示しない。
- 同時表示 layer のnode/subtechnology AABB、edge、scroll/clippingをhard checkする。複数treeは明示offset/groupで横断検査する。
- `route_verified: false`（別名 `route_check`）の近似 route は SVG の破線と route 未検証 warning を確認し、hard crossing/edge-node 検査から除外する。
- density、branch 対称、年代 cadence、canvas/scroll budget は soft report に分ける。

### 差分・往復

- source → model → source の round-trip で、対象 block 以外の bytes が不変か確認する。
- lane の ID/name と絶対 `order`、`route_verified`（別名 `route_check`）は source/CST から再観測できない metadata として
  hard mismatch にしない。比較は node が参照する lane の ordinal、source gridbox の format 由来の route orientation、
  gridbox の format/origin/slot/visibility、node の position/gridbox/template/size/offset/condition/subtechnology binding、top-level template slot、edge の visual/source/target を対象にする。
  proposal の route `true` と inspect の `false` は観測確信度の差であり、視覚契約の不一致とは扱わない。
- compare には変更ファイル、対象 ID、行番号、期待件数、検出した未使用 asset を含める。
- SVG または手動図で、カード、レーン、年代、semantic/visual edge、overlay 境界を目視する。

### 実機

1. ゲームを起動し、対象国で研究画面を開く。
2. folder/tab を切り替え、背景・era band・字幕・カード・線が欠けないことを見る。
3. 横/縦スクロールの端まで動かし、クリック領域と tooltip のずれを確認する。
4. 分岐を順に選び、semantic edge の前提が正しく検査されることを見る。
5. 研究を完了させ、解禁 equipment/modifier と次の node の可視状態を確認する。

ゲームを起動できない環境では、静的検証とスクリーンショットまでを確認済みとし、実機未確認を明記する。
