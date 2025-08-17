# js-scrolltrigger-carousel

GSAP + ScrollTrigger + Tailwind CSS を使った、スクロール連動カルーセルのサンプル実装です。スクロール位置に応じて横方向にスライドするカルーセルを、ピン固定・慣性付きで実現します。フロントエンドのみで動作し、HTMLに簡単に組み込めます。

## サンプルファイル

- `index.html`: 実装サンプル（3セクション構成）
- `movie.mp4`: bodyに配置する背景動画データ
- `yd-logo.svg`: サンプルロゴ画像

## HTML構成（3つのセクション）

1. **ヒーローセクション**（メインビジュアル）
2. **カルーセルセクション**（横スライドするコンテンツ）※ここを pin 固定
3. **CTAセクション**（カルーセルの次に現れるコンテンツ）

## カルーセルセクションのCSS（Tailwind CSS）

```html
<section id="gallery" class="relative z-10 h-screen w-full overflow-hidden">
```
- ビューポートを1画面に固定、はみ出した部分を隠します。

```html
<div id="track" class="flex gap-4 h-full w-max">
```
- 子の合計幅で横に伸びる「帯」を作ります。

```html
<div class="panel flex-shrink-0 w-screen h-full flex flex-col items-center justify-center bg-white/20 p-8">
```
- 各パネル＝100vw、flexの収縮を禁止して等幅を保証します。

これで「横長のトラックを1画面のビューポート内で左へスライドさせる」構造が完成します。

## JavaScript（GSAP + ScrollTrigger）

横方向のギミックは pinとscrubを組み合わせ、横方向の移動量をスクロール距離に一致させて実現しています。

ScrollTriggerのポイントは、次の3つのパラメーターです。

- `pin: true`  
  #galleryセクションをビューポートに固定。ユーザーは縦にスクロールしているのに画面は止まり、内部だけ横に動きます。
- `end: "+=" + getMax()`  
  スクロール可能距離を必要な横移動量と等しくすることで、最後のパネルまで自然に到達するようにしています。
- `scrub: 0.6`  
  スクロール量とアニメーションを同期します。※値を上げると「慣性」が発生します。

さらに、トラック（横並びのコンテンツ）の幅とスクロール距離を一致させることで、ユーザーが縦にスクロールするだけで自然に横移動しているように見せられます。

```js
const getMax = () => track.scrollWidth - container.clientWidth;
gsap.to(track, {
  x: () => -getMax(),
  ease: "none",
  scrollTrigger: {
    trigger: container,
    start: "top top",
    end: () => "+=" + getMax(),
    scrub: 0.6,
    pin: true,
    invalidateOnRefresh: true,
  }
});
```

## 動作確認方法

`index.html` をウェブブラウザで直接開いて動作を確認できます。
もしローカルで正しく動作しない場合は、PythonやNode.jsなどで簡易ウェブサーバーを起動し、
http://localhost:xxxx でアクセスしてください。

例（Pythonの場合）:
```bash
python3 -m http.server
```

## カスタマイズ

- パネル数や内容はHTMLで自由に追加・編集可能です。
- Tailwind CSSでデザインを調整できます。
- GSAP/ScrollTriggerのパラメータで動きや慣性を調整できます。

## ライセンス

このプロジェクトは MITライセンス の下で公開されています。  
商用利用、改変、再配布を含め、自由にご利用いただけます。

---
**ロゴデータ（yd-logo.svg）について**

本リポジトリに含まれる「yd-logo.svg」（YOTSUYA DESIGN Inc.ロゴ）および関連するブランド資産は、YOTSUYA DESIGN Inc.の専有財産です。これらは本プロジェクトのデモ目的でのみ提供されており、MITライセンスの対象外です。

ロゴデータは、YOTSUYA DESIGN Inc.の事前の書面による許可なく、複製・改変・再配布・他プロジェクトでの利用はできません。

**背景動画（movie.mp4）について**

「movie.mp4」はOpenAIのSoraによって生成された動画です。商用利用・再配布・他プロジェクトでの利用は禁止されています。本プロジェクトのデモ目的でのみご利用ください。