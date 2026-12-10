# iHideck

iHideck の開発者のサイト（<https://ihideck.github.io/>）。運営者の名前と、公開しているアプリとサービスの一覧を載せる。Play Console に登録した組織の公式サイトとしても使う。

## 動かす・確かめる

ビルドは無い。手元で見るときは、リポジトリの直下で次を打ち、<http://localhost:8000/> を開く。`Ctrl+C` で止まる。

```sh
python3 -m http.server 8000
```

main に push すると、GitHub Pages が直下のファイルをそのまま公開する。

## 更新のしかた

作品の一覧は、GitHub のプロフィール（[iHideck/iHideck](https://github.com/iHideck/iHideck)）の作品と同じものにそろえる。職務経歴書・技術のアイコンなど、経歴の部分は載せない。

作品を足すときは、次の 2 つを行う。

1. アイコンを `icons/<作品名>.png` に置く。プロフィールの `images/` の 128px の絵を写す
2. `index.html` の、種類に合う `<ul class="apps">` に、ほかと同じ形の `<li>` を 1 つ足す

## ファイル

| ファイル | 中身 |
|---|---|
| `index.html` | サイトの 1 枚だけのページ |
| `style.css` | 見た目 |
| `icons/` | 作品のアイコン |
| `icons/ihideck-studio*` | 屋号 iHideck Studio のロゴ。ファビコンと上の帯に使う。白い縁取りは暗い背景で頭と触角を見せるためのもの |
| `googleab130f9a425a9929.html` | Google Search Console の所有者の確認のファイル。消すと確認が外れる |
| `.nojekyll` | GitHub Pages に Jekyll を通させず、ファイルをそのまま出させる |
