# バニラ / Workshop corpus 調査

## 調査範囲と再現性

この記録は、本体インストールの研究 GUI・技術定義と、ユーザーが指定した Steam Workshop corpus（ゲーム app ID
394360）のうち、研究/技術 tree を変更する 8 件を同じ観点で読んだスナップショットである。行番号は調査時の
ファイルに対する代表位置であり、更新版では `rg -n` で再確認する。国家方針、単なる数値調整、研究画面に関係しない
asset はこの美学抽出の対象にしない。

再調査の入口:

```text
rg -n "name = .*folder|gridboxtype|slotsize|format =|drag_scroll|clipping" <vanilla-root>/interface/countrytechtreeview.gui
rg -n "folder =|position =|path =" <vanilla-root>/common/technologies
rg -n "name = .*folder|gridboxtype|slotsize|format =|drag_scroll|clipping" <workshop-root>/<workshop-id>/interface/countrytechtreeview.gui
rg -n "folder =|position =|path =" <workshop-root>/<workshop-id>/common/technologies
```

## 対象と観測

| 区分 | Workshop ID / 名称 | 代表ファイルと行 | 観測した配置・接続のパターン | skill への抽象化 |
|---|---|---|---|---|
| 本体 baseline | Vanilla | `interface/countrytechtreeview.gui:42-318`、`common/technologies/infantry.txt:32-68`、`common/technologies/artillery.txt:1592-1697` | folder ごとに scroll/container を持ち、`LEFT` と `UP` 系の gridbox が混在する。技術側には年代 macro と局所的な枝がある | format は名前ではなく transform として測る。主幹・枝・余白を別に設計する |
| Workshop | 1778255798 / Extended Tech Tree 1960 | `interface/countrytechtreeview.gui:70-414`、`common/technologies/support.txt:66-129` | 一つの folder 内に意味別 gridbox を多数並べ、年代を大きく延長する。コメント行の古い案も存在する | semantic lane と era rail を先に分け、コメント抽出を現行配置へ混ぜない |
| Workshop | 1137372539 / BlackICE Historical Immersion Mod | `interface/countrytechtreeview.gui:32-66,593-629`、`common/technologies/TRM_armour_USA.txt:142-191` | 特定カテゴリーの gridbox と専用年代 macro を組み合わせ、同じ形式のカードを横へ展開する | category→gridbox 対応表と macro の定義元を記録し、名前の類推をしない |
| Workshop | 2149567872 / World Ablaze (9.6) | `interface/countrytechtreeview.gui:50-71,304-322,574-595`、`common/technologies/infantry_usa.txt:31-84` | 通常 folder と国別 folder を分け、同じ画面構造の中で意味レーンを増やす。技術側は年代ごとの枝と合流を持つ | 同時表示 group、overlay、国別 lane を区別し、同じ origin を機械的に衝突扱いしない |
| Workshop | 2438003901 / The New Order: Last Days of Europe | `interface/countrytechtreeview.gui:115-120,291-344`、`common/technologies/helicopter_techs.txt:11-74` | naval 系の gridbox で slot 高が幅と異なる（70×80）。専用 scrollbar と技術 folder を使う | slot width/height を別々に実測し、正方形・固定間隔を前提にしない |
| Workshop | 2677872257 / Ultimate Tech Tree : New Horizon | `interface/countrytechtreeview.gui:41-61,287-371,637-657`、`common/technologies/armor.txt:35-54,121-130` | infantry に多数の専門 gridbox、armour に `UP` の gridbox を置き、地形/装備系の分岐を別 lane にする | 2〜5 方向のハブ、中央合流、意味レーンを視覚線より先に設計する |
| Workshop | 2777392649 / Millennium Dawn: A Modern Day Mod | `interface/countrytechtreeview.gui:38-58,326-397,515-527`、`common/technologies/missile_defense.txt:59-124` | 長い年代範囲を macro で rail 化し、専門カテゴリーと小型 gridbox を併置する | 年代 cadence と scroll budget を別に管理し、canvas を無制限に伸ばさない |
| Workshop | 2993766165 / Vanilla Navy Rework | `interface/countrytechtreeview.gui:1515-1550,1580-1745`、`common/technologies/MTG_naval.txt:1-61,93-116`、`interface/z_navy_techtree.gfx:1-38` | 1922/1936/1940/1944 の年代 rail、destroyer/cruiser 等の subtitle、専用 sprite 群を階層化する | 背景→時代帯→字幕→カード→edge の視覚階層を固定し、GFX/loc と配置を別検証する |
| Workshop | 3401920657 / New Tech Rework | `interface/countrytechtreeview.gui:41-61,287-371`、`common/technologies/artillery.txt:24-60,111-122` | 標準 lane に加え、forest/desert/shock のような意味別 gridbox を追加する | lane 名、rank、年代、gridbox の契約を semantic contract に明示する |

## 抽出した設計原則

### 1. レーンと年代は別の軸

技術定義の x/y は、そのまま画面上の横/縦を意味しない。`LEFT` では
`screen_x = origin_x + local_y * slot_w`、`screen_y = origin_y + local_x * slot_h`、`UP` と `UPPER_LEFT` では
通常軸となる。年代を rail にするか、意味カテゴリーを rail にするかを先に決め、gridbox の format と実 slot を
使って screen 座標へ変換する。

### 2. 2〜5 方向の分岐と中央合流

多数の専用カテゴリーをただ横並びにすると、線の本数だけが増える。選択点を 2〜5 方向のハブとしてまとめ、共通の
解禁へ戻る枝は中央合流へ集める。意味 edge と visual edge を分け、見せる必要のない補助線は描かない。

### 3. 年代のリズムとスクロール予算

長い年代を扱う corpus では macro が rail の読み順を担う。年代間隔を均一にする箇所と、時代境界に余白を置く箇所を
分ける。巨大な canvas で密度不足を隠さず、container、clipping、scrollbar、カード AABB の外接範囲を一つの budget として確認する。

### 4. 背景からカードまでの階層

専用 subtitle や sprite 群がある例でも、装飾を技術 node と混ぜない。背景、時代帯、字幕、カード、接続線を順序化し、
GFX の欠損、localisation の長さ、click target を個別に検査する。

### 5. 同じ origin は表示契約で判断

同じ origin の gridbox は、同一画面に同時表示されるとは限らない。category/DLC の切替、国別 view、独立 overlay なら
別 group として扱う。同時表示時だけ実 AABB と線の交差を hard error にする。原点共有を理由に無条件で上書きしない。

### 6. 条件表示と hard finding の扱い

表示条件は group 名の差だけで相互排他とみなさない。`inspect` は条件から group を作らず全 node を `default` 面へ置き、
同じ DLC predicate の正/NOT 補対だけを pairwise で除外する。異なる predicate、無条件対条件、条件の組合せを証明できない場合は
同時表示として AABB・線・edge-node を検査する。tech→gridbox の exact seed がない推定は
`gridbox_assignment_inferred` warning（方法・node・件数）へ記録し、候補が一意でなければ統合を止める。

バニラ `electronics_folder` で実測した14件の実寸 AABB 衝突を追跡する場合、その結果は固有IDではなく監査結果として hard finding
に保持する。条件で相互排他を証明できない実寸 AABB 衝突を `allow`、overlay、density の soft 化で隠さず、template・position・offset・route
を修正してから統合する。共通 source/target stub は T 字 branch/merge として
許容するが、fan-out 後の再交差や非incident node への接触は hard error である。

## 反面教師として記録するもの

- 巨大 canvas と不均一な scroll/clipping の組み合わせ。
- 固定間隔だけで template の実寸を無視する配置。
- コメント行や古い macro を現行 node として抽出すること。
- 同時表示か不明な重複を「正常」と決め打ちすること。
- self-loop、定義元不明の macro、参照切れの GFX/localisation。
- 全ファイルを広く置換し、対象外 folder や手動配置を上書きすること。

## ライセンス境界と利用方法

Workshop は構造と配置パターンを観測するためだけに参照する。Mod のコード、GUI 断片、画像、loc 文、sprite 名を
成果物のテンプレートとして再配布・直写ししない。新しい実装は semantic contract と対象 project の既存資産から
作り、必要な画像は権利を確認した新規資産または許諾済み資産を使う。各 Workshop の license/readme が優先し、確認できない
資産は利用せず、調査行の出典だけを review 記録に残す。

## 調査結果の扱い

ここでの行番号、密度 0.06〜0.21、template 実寸はスナップショットの観測値であり、普遍的な合格点・固定値ではない。
対象 Mod の現行 GUI を再読し、実 AABB、format、同時表示 group、scroll bounds を更新してから blueprint を作る。
