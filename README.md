# reso-item-template-anchor

TRPG base のテンプレートに入れ物を置き、基準とスポーンの 2 つの目印で、取り出したときの配置とスポーンの位置・向きを決めるアイテムです。収納するとスポーンは元に戻ります。

## 使い方

入れ物の上（板の下端が床から約 1.6 m）に、使い方の説明画像（`Usage guide`。元は `assets/usage-guide/`）を常に表示します。

1. インスペクターで、入れ物（`reso-item-template-anchor`）をテンプレートの root の直下に 1 個置きます。取り出し中は、テンプレートの root の親が TRPG base の `activeTemplateContainer` になります。探偵事務所の `Template placement` とは同じテンプレートで併用しません。
2. 基準の目印（`Base marker`、青）の位置が床の基準点、その正面が取り出したときの正面になります。スポーンはスポーンの目印（`Spawn marker`、緑）の位置と向きに移ります。どちらも向きは水平成分だけを使います。
   - 目印は掴んで動かすか、インスペクターで目印本体の Slot（`Base marker`・`Spawn marker`）の位置と向きを調整します。
   - 円盤（`Point`）は基準点、矢印（`Arrow`）は正面の向きの目安です。これらの子 Slot だけを動かしても反映されません。
   - スポーンを動かしたくない場合は、`Spawn marker` の Slot を無効にします。
3. 新しく作る場合は、通常どおりテンプレートにするだけで、取り出したときに自動で配置されます。取り出し中のテンプレートに入れ物を足した場合や目印を調整した場合は、目印を離してから「反映」（`Apply button`、`Base marker` の横のオレンジの立方体）を押し、テンプレートを保存します。TRPG base の無い制作ワールドでは、「反映」を押しても何も動きません。
4. テンプレートを収納するか、`Spawn marker` を無効にして「反映」すると、移動したスポーンは元の位置と向きに戻ります。動かすのはワールドの `Root/SpawnArea` です。これが無いワールドでは、テンプレートの配置だけを行います。

## 注意

- 対象は TRPG base 3.0（TRPG Template Setter 3.0.1）の標準配置です。Setter を更新したときは #7 の基本動作を確かめ直してください。
- スポーンの半径やほかのスポーン（テンプレート内の `CommonSpawnArea` を含む）は変えません。出現点が目印の位置とずれることがあります。
- 傾けたり、拡大・縮小したり、移動したりした TRPG base には対応しません。

## 制作

Resonite の `item` 制作用リポジトリ。宣言の入口は `content/main.json`、ProtoFlux のソースと manifest は `flux/` にある。

agent-workspace に登録してから、そのリポジトリ専用の常設 studio worktree で制作する。登録、同梱スキルの読み込み、制作開始は [制作ガイド](docs/production.md) を参照する。すでに初期化済みのため `resoloop init` は実行し直さない。

オフライン検証: `./scripts/verify.sh`。実機での動作と保存後の確認は別に行う。
