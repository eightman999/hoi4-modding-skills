---
name: hoi4-techtree-creator
description: "HOI4研究ツリーの新設・配置・接続・外観変更を設計し、GUI等へ統合・検証する。数値調整だけ、国家方針の作成は対象外。"
---

# HOI4 研究ツリー設計・作成

このスキルの成果物は、技術の意味（何を解禁し、どの順で学ぶか）と視覚配置（どこに見せるか）を
別々に設計し、その間を検証可能な blueprint で結ぶ。見栄えだけの座標変更や、既存ファイルの一括
置換を先に行わない。

## 使う参照資料

必要なものだけを順に読む。

- 美学・分岐・余白・反面教師を決めるときは [aesthetic-grammar.md](references/aesthetic-grammar.md)。
- canonical Layout XML v2 の意味契約、座標変換、hard/soft 判定、SVG を扱うときは [layout-blueprint.md](references/layout-blueprint.md)。
- 技術定義、GUI、GFX、localisation を対象 Mod へ結合するときは [hoi4-integration.md](references/hoi4-integration.md)。
- バニラと Workshop の観測事実・採用理由を確認するときは [corpus-study.md](references/corpus-study.md)。
- `countrytechtreeview.gui` の実測方法だけが必要なときは [gui-templates.md](references/gui-templates.md)。固定コードを転用しない。
- 実行可能な架空例は [assets/layout-blueprint.example.layout.xml](assets/layout-blueprint.example.layout.xml)（JSON互換例も併記）。複数treeの同時表示例は
  [assets/layout-view.example.json](assets/layout-view.example.json)。

## workflow

### 1. scope と corpus を固定

対象 Mod、対象 folder、表示言語、ゲーム版、同時表示される DLC/category を記録する。根拠はバニラまたは
ユーザーが指定した Workshop corpus に限定し、Mod のコード・画像・文章を直接コピーしない。参照した
Workshop ID、相対ファイル、行番号、観測日を作業メモに残す。対象外の corpus を混ぜない。

### 2. semantic contract を先に作る

各技術に `id`、意味的役割、解禁内容、`start_year`、`rank`、意味レーン、folder/gridbox、`visibility_group`、
`visibility_condition`、親子関係を割り当てる。`inspect` は条件から group を発明せず全 node を `default` 面へ置き、
同じ DLC predicate の正/NOT 補対だけを pairwise で相互排他として扱う。異なる predicate、無条件対条件、判定できない条件は
同時表示として検査する。手書きで複数 group を指定した場合は `visibility_group_separation_assumed` exception として根拠を残す。
node の GUI `position` は保持し、必要な実矩形差分だけ `offset`（別名 `aabb_offset`）へ分ける。接続は「ゲーム上の unlock を表す
semantic edge」と「画面に線を描く visual edge」を分け、visual edge の route は `route_verified`（別名 `route_check`、既定 true）で
実測済みか近似かを明示する。`ignore_for_layout` は semantic edge を保持し、visual edge と layout topology から除外するが、
実機表示は保証しない。subtechnology自身は`child_id`、親template内の`slot_name`、`order`だけを持ち、
`position`、`gridbox`、`rank/lane`、`offset`、`size`を持たせない。slot geometryはtop-level templateへ一度だけ記録し、
実AABBは親とtemplateからruntime派生する。HOI4入力でsubtechnologyに有効な`folder.position`や座標様fieldがあればhard errorとして除去対象にし、
slotを実GUIから解決できない場合もfallback座標を捏造せずhard停止する。既存 `id`、localisation key、GFX 名は無断で変更しない。
年、ID、対象 gridbox、macro の意味が確定できない場合は仮置きせず停止する。

### 3. archetype を選び blueprint を作る

主幹、意味レーン、年代レール、2〜5 方向の分岐ハブ、中央合流、対称枝、余白の役割を決め、[layout-blueprint.md](references/layout-blueprint.md)
の schema で配置案を作る。実際の GUI template の width/height から AABB を取り、固定 70 px の前提で詰めない。
通常techはsourceに`enable_equipments` blockがあれば空でもfolderの`_item`、無ければ`_small_item`を選ぶ。
gridboxの`slotsize`は配置pitchに限定し、card種別の判定や実寸の代用に使わない。期待するtemplateが無ければhard停止する。
`LEFT`、`UP`、`UPPER_LEFT` の座標変換を gridbox ごとに適用する。`visibility_group` は省略時 `default` とし、同じ group 内だけで
overlap/crossing/edge-node/density を計算する。同じ origin の gridbox でも同時表示しない category/DLC 切替の独立 overlay なら
group ごとに分離し、原点が同じという理由だけで重複エラーにしない。分岐/合流は lane order の平均に加えて、format と offset を適用した
実 AABB のpixel中心も揃える。pixel lane軸はflowだけで決めず、local lane軸をformatで投影する。horizontal flowではlocal yがlaneなので
`LEFT→screen x`、`UP系→screen y`、vertical flowではlocal xがlaneなので`LEFT→screen y`、`UP系→screen x`となる。
visual route は renderer のformat契約に従い、`LEFT`はsource bottom→target topの縦経路で
`mid_y = (source.bottom + target.top) / 2`、`UP`/`UPPER_LEFT`はsource right/left→target left/rightの横経路で
`mid_x = (source side + target side) / 2`を使う。tech→gridbox の直接 seed が無く推定した場合は
`gridbox_assignment_inferred` warning を残す。small-template のバニラ由来 2 px bleed は slot_overflow に数えない。
subtechnologyは親カードとの構造上の包含だけを除外し、兄弟slot、別カード、visual edgeとの交差をhard検査する。親外への
張り出しはsoft warningとして記録しつつcanvas/density/scroll外接範囲へ含める。

### 4. lint と視覚確認

ツールが存在する場合は、次の汎用入口を使う（絶対パスや特定 Mod のパスを埋め込まない）。

```text
python3 <techtree-editor-root>/tools/layout_blueprint.py arrange blueprint.layout.xml --output arranged.layout.xml --svg arranged.svg
python3 <techtree-editor-root>/tools/layout_blueprint.py rebase-gridboxes blueprint.layout.xml --output rebased.layout.xml --origin-x 200 --origin-y 120 --slot-width 70 --slot-height 70
python3 <techtree-editor-root>/tools/layout_blueprint.py pack-gridboxes blueprint.layout.xml --output packed.layout.xml --card-gap 0 --rank-gap 0 --grid-gap 0 --fail-on error
python3 <techtree-editor-root>/tools/layout_blueprint.py check arranged.layout.xml --svg arranged.svg --fail-on error
python3 <techtree-editor-root>/tools/layout_blueprint.py check arranged.layout.xml --svg arranged.overlay_a.svg --svg-visibility-group overlay_a --fail-on error
python3 <techtree-editor-root>/tools/layout_blueprint.py check-view layout-view.json --output combined.layout.xml --report-json combined.report.json --svg combined.svg --fail-on error
```

`arrange` は新規 tree の案を生成してもよいが、既存 tree に対する自動適用は proposal の出力に限定する。
既存配置のglobalな疎密だけを調整するときは `rebase-gridboxes` でgridbox原点・slot pitchを別XMLへ変換し、
node/edge/sourceを不変に保つ。絶対原点の統一とanchor周りのscaleを同時指定せず、意図した変換を一種類ずつ比較する。
card実寸と既存pitchが食い違うtreeは`pack-gridboxes`でlaneを0始まりへ正規化し、使用gridboxだけを実寸でpackした別XMLを作る。
提案XMLをsourceへ反映する前後で意味graph、ID、効果、pathが不変であることと、再inspectのAABB errorが0であることを確認する。
`check` の hard correctness と、density・対称性・年代リズム・スクロール予算などの soft aesthetics を別々に報告する。`route_verified: false`
（別名 `route_check`）は SVG 破線と warning で示し、近似 route を hard crossing/edge-node 判定へ入れない。
相互排他的な `visibility_group` は group ごとに `--svg-visibility-group GROUP` を指定してSVGを出力する。無指定のcombined SVGは
要素が重なり得るため、group別のカード・線・字幕を個別に視覚確認する。
複数folder/treeを同じ画面に出す場合は`check-view` manifestへ各blueprintのscreen `offset`、取り込むlocal group、同時表示
`visibility_group`を必須指定する。同じsurfaceのnode/subtechnology/edgeを横断検査し、異なるsurfaceの分離は
`view_visibility_group_separation_assumed` exceptionとして残す。container offsetを推測しない。
同一 source/target の共通 stub は正当な T 字 branch/merge として扱うが、fan-out 後の再交差や非incident node への接触は hard error とする。
バニラの `electronics_folder` で実測した14件の実寸 AABB 衝突は、固有IDではなく監査結果として扱う。条件で相互排他を証明できない
実寸 AABB 衝突はすべて hard とし、例外や soft 化で隠さず、配置・template・offset・route を修正するまで統合しない。
検証rendererの性能cacheはcanonical Layout XMLを再読込したblueprint/geometryだけを対象にする。lintとrendererの同一geometryは
共有してよいが、raw modelを代替表示へ使わず、model command・undo・redo後はcacheを明示無効化する。
入口が無い環境では手動 review（座標表、AABB、接続、表示範囲、SVG 相当の図）を行い、ツール検証済みとは報告しない。

### 5. target Mod へ安全に統合

技術定義、folder position/path、GUI の folder/gridbox/template/sub-tech/path 表示、GFX sprite、localisation を
相互参照し、アンカーを限定した最小差分を作る。変更前に fingerprint とバックアップを作り、preview した差分だけを
適用する。広い `replace_path`、定義元を解決できない macro、コメント行の誤抽出、既存 ID の改名、既存定義の削除を行わない。
詳細は [hoi4-integration.md](references/hoi4-integration.md) に従う。

### 6. round-trip と実機で確認

静的な括弧・参照・macro・GFX/localisation 検査、`HOI4 input → canonical Layout XML → decoded tree`の再読み込み、変更前後の compare、HOI4 script の
parse/serialize round-trip、group別を含むスクリーンショットを実行する。compareではlaneの参照ordinalとformat由来route orientationを
使い、lane ID/name・絶対order・`route_verified`のmetadata差をhard mismatchにしない。その後ゲームを起動し、対象国の研究画面を開き、folder
切替、スクロール、各分岐のクリック、前提を満たす研究、研究完了と解禁結果を確認する。hard error が残る場合は
完了にしない。soft budget の未達は数値と理由を明記する。

## 判定境界

- 対象: 研究/技術 tree の新規作成、folder/gridbox の設計、ノードの再配置、接続の読みやすさ、template/GFX/loc を含む外観改善。
- 対象外: 研究効果の数値だけを変える作業、国家方針 tree、対象を確定しないままの全 Mod 自動整形。
- 新規 tree は合意した blueprint の後に実装する。既存 tree の自動 layout は、明示承認前に適用しない。
- 根拠を確定できない値や推測した folder/ID を成果物へ残さない。

## 完了チェック

1. scope/corpus と参照行を記録した。
2. semantic contract と視覚例外（`visual=false`、`allow_backward`、`route_verified`、`visibility_group`、`visibility_condition`、offset、subtechnology binding/template slot、overlay、small-template、`ignore_for_layout`）を明示した。subtechnology自身に座標fieldが無く、推定割当は `gridbox_assignment_inferred` warning として根拠を記録した。
3. 親cardとsubtechnologyを含む実 AABB、gridbox format、scroll/clippingを検査した。共通stubのT字branch/mergeとfan-out後の再交差を区別した。複数treeを同時表示する場合は明示offset/groupで横断検査した。
4. inputからcanonical Layout XMLへ直列化し、そのXMLを再読込したtreeだけでrenderer/lint/SVG/reportを得た。hard と softを分離し、バニラ `electronics_folder` の14件の実寸 AABB 衝突、fan-out 後の再交差、非incident 接触を例外で隠していない。
5. 変更差分・round-trip・スクリーンショット・実機操作を確認した。
6. 未確認項目と、手動 review に切り替えた項目を正直に報告した。
