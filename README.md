# 横浜関内ヨーヨー練習会

https://kannai-yoyo.tsuchiya.yokohama/ のソースです。GitHub Pages 標準の Jekyll で、push すると自動で公開されます（1分ほどかかります）。

## お知らせを書く

1. GitHub の画面で `_templates/new-post.md` を開き、中身をコピーする
2. `_posts/` を開いて「Add file」→「Create new file」を押す
3. ファイル名を `日付-practice-開催日.md` にする（例：`2027-01-08-practice-20270115.md`）
4. 貼り付けて、次の項目と本文を書き換える
   - `title`：記事のタイトル
   - `date`：公開する日時。未来の日時にすると、その日時を過ぎてから次に push したときまで表示されない
   - `permalink`：`/archives/番号/`。番号は直前の記事の続き（下の一覧を参照）
   - `description`：検索結果と共有カードに出る説明文。開催日・時間・会場を `event` と同じ内容で書く
   - `event`：記事の上に出る「開催の概要」の案内札。`date`（開催日）・`time`・`place`・`place_url`（会場のサイト、なければ行ごと消す）・`fee`。いつもと違う会場なら `access` に行き方を箇条書きで足せる（例は記事 69）
   - `event` の `start`・`end`・`address`：検索エンジンに開催情報を伝えるための値で、画面には出ない。`start`（開始）と `end`（終了）は `"2027-01-15T19:00:00+09:00"` の形で、`date`・`time` と同じ日時を書く。`address` は会場の住所（横浜武道館は `神奈川県横浜市中区翁町2-9-10`、戸部コミュニティハウスは `神奈川県横浜市西区御所山町1-8`）。`start` がない記事には開催情報を出さない
5. 「Commit changes」を押す

### 使っている記事番号

| 番号 | 記事 |
|---|---|
| 8 | はじめまして！横浜関内ヨーヨー練習会ブログへようこそ |
| 18 | 2024年6月14日練習会開催のお知らせ |
| 30 | 2024年7月5日練習会開催のお知らせ |
| 33 | 2024年8月9日練習会開催のお知らせ |
| 41 | 2025年2月21日 練習会開催のお知らせ |
| 47 | 2025年4月18日 練習会開催のお知らせ |
| 50 | 2025年6月20日 練習会開催のお知らせ |
| 64 | 2026年6月5日 練習会開催のお知らせ |
| 69 | 2026年7月25日 練習会開催のお知らせ |

次の記事は **70** から。記事を足したら、この表にも1行足す。

51〜68 番は、S3 で公開していた時期に使っていた可能性がある（64 と 69 は X に URL を貼っている）。過去の URL と重ならないよう、使わないこと。

## 写真を載せる

1. `assets/images/` を開き、「Add file」→「Upload files」で画像を上げる
2. 記事の中に `![写真の説明](/assets/images/ファイル名.jpg)` と書く

スマートフォンの写真は大きいので、長い辺を1600px ほどに縮めてから上げると表示が速くなる。

## トップページの「次回の練習会」

`_data/next.yml` を書き換える。表示するときは `show: true`、開催予定がないときは `show: false`。

## 固定ページ

`access.md`・`about_us.md`。（「来場者プレゼント」`/gift/` と「ご支援のお願い」`/help-support/` は 2026年12月に廃止し、トップへ転送している）メニューの並び順は各ファイルの `nav_order`。検索結果と共有カードに出る説明文は `description`。

## 手元で表示を確かめる（任意）

```bash
docker run --rm -it -v "$PWD":/srv/jekyll -w /srv/jekyll -p 4000:4000 ruby:3.3 \
  sh -c 'bundle install && bundle exec jekyll serve --host 0.0.0.0'
```

http://localhost:4000/ で見られる。

## そのほか

- 見た目は `assets/css/site.css` だけで作っている（白地に明朝、朱色の差し色）。色は先頭の `--ink`（文字）と `--shu`（差し色）を変えると全体が変わる。トップの大見出しの下のひとことは `index.html` の `hero-lead`
- 共有画像（X などのリンクカード）は `assets/images/og-image.png`（1200×630）で、全ページ共通。記事ごとに変えるときは、その記事に `image: /assets/images/ファイル名.png` を書く
- アイコンは `favicon.ico`・`assets/images/favicon.svg`・`assets/images/apple-touch-icon.png`
- メニューの表示名は各ページの `nav_title`。検索結果とタブの名前は `title`。ページ内の大見出しを `title` と変えたいときは `heading` を書く
- 旧 URL の yoyo-kannai.tsuchiya.yokohama は、別のリポジトリ [kannai-yoyo/yoyo-kannai-redirect](https://github.com/kannai-yoyo/yoyo-kannai-redirect) から、このサイトの同じページへ転送している
- Google Tag Manager の ID は `_config.yml` の `gtm_id`。計測をやめるときは、その行を消す
