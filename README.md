# 灰域脱出 GRAYLINE

2D ドット絵・見下ろしの脱出シューター。灰が降りつづける封鎖都市から、生きて持ち帰れ。

ゲームの配布用のリポジトリです(コードはここにはありません)。Windows 版と Mac 版があります。

## 遊び方(Windows)

1. [Releases](https://github.com/windscale777/grayline/releases/latest) から `GRAYLINE-<版>.zip` をダウンロードする
2. zip を広げ、中の `GRAYLINE` フォルダを好きな所(デスクトップなど)に置く
3. `Grayline.exe` を開く。「PC を保護しました」と出たら「詳細情報」→「実行」

## 遊び方(Mac)

1. [Releases](https://github.com/windscale777/grayline/releases/latest) から `GRAYLINE-mac-<版>.zip` をダウンロードして広げる(`GRAYLINE` フォルダはダウンロードに置いたままでも、デスクトップなどに移してもよい)
2. はじめて開く前に 1 度だけ、ターミナルに次の 1 行をコピーして貼りつけ、Enter(Apple の有料の署名をしていないため。しないと「壊れているため開けません」と出る)。Grayline.app を探して準備し、ゲームを開く

```
APP=$(find ~/Desktop ~/Downloads ~/Documents ~/Applications /Applications -maxdepth 4 -name Grayline.app -type d -prune 2>/dev/null | head -n 1); if [ -n "$APP" ]; then echo "$APP"; xattr -cr "$APP" && codesign --force --deep --sign - "$APP" && open "$APP"; else echo "Grayline.app が見つからない"; fi
```

   見つからないと出たときは「xattr -cr 」(最後に空白)と打ち、Grayline.app をターミナルの窓へドラッグして Enter。次に「codesign --force --deep --sign - 」と打ち、もう一度ドラッグして Enter
3. 次からは `Grayline.app` を開くだけ(Intel・Apple シリコンのどちらでも動く)

新しい版が出ると、開いたときに自動で入れかわります(セーブはそのまま)。Windows と Mac は同じ版なら、いっしょに出撃できます。

## オンライン

遊ぶにはログインが要ります(オフライン版はありません)。名前とパスワードだけで登録します(メールなどは集めません)。PC はパスワードを覚えず、自動ログインの鍵だけを覚えます。サーバーに置くのは、名前・パスワードの scrypt・自動ログインの鍵の sha256・持ち物とお金・娯楽室のランキングです。娯楽室はゲームの中のお金だけで遊びます。

## 素材

絵・効果音 [Kenney](https://kenney.nl)(CC0)/ 文字 DotGothic16(SIL Open Font License 1.1)
