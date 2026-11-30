# 灰域脱出 GRAYLINE

2D ドット絵・見下ろしの脱出シューター。灰が降りつづける封鎖都市から、生きて持ち帰れ。

ゲームの配布用のリポジトリです(コードはここにはありません)。Windows 版と Mac 版があります。

## 遊び方(Windows)

1. [Releases](https://github.com/windscale777/grayline/releases/latest) から `GRAYLINE-<版>.zip` をダウンロードする
2. zip を広げ、中の `GRAYLINE` フォルダを好きな所(デスクトップなど)に置く
3. `Grayline.exe` を開く。「PC を保護しました」と出たら「詳細情報」→「実行」

## 遊び方(Mac)

1. [Releases](https://github.com/windscale777/grayline/releases/latest) から `GRAYLINE-mac-<版>.zip` をダウンロードして広げ、`GRAYLINE` フォルダをデスクトップなどに置く
2. はじめて開く前に 1 度だけ、ターミナルで次の 2 行を打つ(Apple の有料の署名をしていないため。しないと「壊れているため開けません」と出る)

```
xattr -cr ~/Desktop/GRAYLINE/Grayline.app
codesign --force --deep --sign - ~/Desktop/GRAYLINE/Grayline.app
```

3. `Grayline.app` を開く(Intel・Apple シリコンのどちらでも動く)

新しい版が出ると、開いたときに自動で入れかわります(セーブはそのまま)。Windows と Mac は同じ版なら、いっしょに出撃できます。

## オンライン

遊ぶにはログインが要ります(オフライン版はありません)。名前とパスワードだけで登録します(メールなどは集めません)。PC はパスワードを覚えず、自動ログインの鍵だけを覚えます。サーバーに置くのは、名前・パスワードの scrypt・自動ログインの鍵の sha256・持ち物とお金・娯楽室のランキングです。娯楽室はゲームの中のお金だけで遊びます。

## 素材

絵・効果音 [Kenney](https://kenney.nl)(CC0)/ 文字 DotGothic16(SIL Open Font License 1.1)
