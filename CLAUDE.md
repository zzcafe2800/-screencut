# 便利くんzz (screencut) — 引き継ぎメモ

公開サイト: https://zzcafe2800.github.io/-screencut/ (GitHub Pages, `main` ブランチを配信)
作者: ゆめ (@zzcafe_280)。goghの非公式ファンツール。やり取りは日本語。

## ファイル構成
- `index.html` (約1MB・単一ファイル): 便利くんzz本体。加工くん / 作るくん(サムネ・クリエ) / 回転くん を含む。JSは約12000行、末尾の大きな `<script>` に集約。
- `menu.html` クリエくん(メニュー表メイカー) / `houmon.html` ほうもんくん / `heyasamune.html` 部屋サムネくん v0.3
- 画像: `a1.png` `icon.png` `pre1.png` ほか

## index.html の要点
- アイテム定義: `const CATEGORIES = [{name, items:[{name,w,h,note?}]}]` (157件)。比率は gogh の「貼れる画像の比率」。
- アイコン: `ItemIcons` (CATEGORIES の直後) が全アイテムに SVG を自動生成して `item.icon` に入れる。形=比率、大きさ=XL〜SS段階、ドリンクはラベル面の比率。ぬい系は顔なし。新しい形は `shape()` に分岐を足す。
- 描画は `draw()`、保存は `save()`。保存系は「アイテム選択あり(比率あり)」と「なし」で経路が違う(なし=`bakeBaseFrames()`、1×1のとき)。
- 状態は `state` オブジェクト。レイヤーは `state.layers`、2枚以上は `compositeAllLayers()` で合成。

## これまでにやったこと
1. 保存バグ修正: アイテム未選択だと反転/回転/明るさ/単純化が保存に反映されない → `bakeBaseFrames()` で修正。
2. アイテム未選択でも分割(2×2等)が効くように (`recalculateFrame` / `draw` / `save`)。
3. 全アイテムのイラストアイコン自動生成 (オリジナル。gogh の3D画像はコピーしない)。
4. 上記を `main` に反映済み。

## 未対応・次にやること
- gogh に追加された新アイテムを CATEGORIES に追加 (名前・カテゴリ・比率が必要。参考: Steamガイド「【gogh】Aspect ratio / 貼れる画像の比率まとめ」)。お部屋エディターが手元PCの別プロジェクト「GOGHおへや2」にあり、そこから「画像を貼れるアイテム」と画像比を取り出したい。
- 新アイテムごとにアイコンも描く(必要なら `ItemIcons.shape` に形を追加)。
- 動画読み込み、加工くんのプレビュー、部屋サムネくんの組み合わせバグは未検証。

## 作業ルール
- Playwright(Chromium)でブラウザ動作確認すると早い。`file://` で index.html を開き、「加工くん」→「はじめる」→ `#file` に画像を入れる。
- 公開するときは `main` に反映。ユーザーの許可を取ってから。PRは頼まれたときだけ。
