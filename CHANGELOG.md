<a id="jp"></a>
**日本語** ・ [English](#en)

# 更新履歴

AI Session Archiver（ASA）の更新履歴です。ASA は **Windows アプリ本体**と **Chrome 拡張機能**の 2 つで動くため、それぞれ分けて記載しています。バージョン番号も別々に進みます。

- **本体**：ストア（BOOTH）または GitHub の配布ページから入れ替えて更新します。
- **拡張機能**：Chrome ウェブストアから自動で更新されます。手動の操作は不要です。

---

## 本体アプリ（Windows）

特に書いていない限り、3 つの版（ChatGPT 版 / Claude 版 / Gemini 版）で共通の内容です。

### ChatGPT 版 v1.0.5.17 / Claude 版・Gemini 版 v1.0.5.16（2026-12-20）

拡張機能の今回の更新（ChatGPT 版・Gemini 版 1.0.5.8、Claude 版 1.0.5.9）と合わせてお使いください（拡張機能は Chrome ウェブストアから自動で更新されます）。

**3 版共通**

- 画面から読み取って保存する時（一時チャットやキャプチャモードなど）、Markdown でコードが ``` で囲まれず、本文と見分けられなかったのを直しました
- アドオンの取り込みのために自動で起動した ASA が、そのあと普段の保存に使っていても、しばらくすると終了してしまうのを直しました

**ChatGPT 版・Claude 版**

- プロジェクト名に「/」や「:」などの記号があっても、プロジェクト名のフォルダが余計に何階層も作られないようにしました

**Claude 版・Gemini 版**（ChatGPT 版は v1.0.5.16 で対応済みの内容です）

- アドオンの取り込み画面に別の AI のエクスポートを入れた時、その AI の ASA が古い版（v1.0.5.14 以前）なら、エラーを出さずに更新をお願いする案内を出すようにしました
- 更新のお知らせに出る入手先から Lemon Squeezy を外しました（BOOTH と GitHub の 2 つになります）
- 配布 zip に拡張機能を入れるのをやめました。拡張機能は Chrome ウェブストアから入れてください（zip 内の拡張機能を手動で読み込んでも、本体とつながりませんでした）

### v1.0.5.16（2026-12-04）— ChatGPT 版のみ

ChatGPT 版だけの更新です。Claude 版・Gemini 版は v1.0.5.15 が最新のままです。

- 表やグラフ、ボタンなどを組み合わせた回答（カード形式）を含む会話で、保存が途中で止まって終わらなくなっていたのを直しました。2026 年 11 月下旬の Microsoft Edge の更新から起きていました
- ASA で描けない部品（ChatGPT の動かして見る図など）を、黙って消したり意味の無い文字で残したりせず、「保存できませんでした」という印とサイトの説明文をその場所に残すようにしました（HTML / PDF / Markdown / テキスト）
- アドオンの取り込み画面に別の AI のエクスポートを入れた時、その AI の ASA が古い版（v1.0.5.14 以前）なら、エラーを出さずに更新をお願いする案内を出すようにしました
- 配布 zip に拡張機能を入れるのをやめました。拡張機能は Chrome ウェブストアから入れてください（zip 内の拡張機能を手動で読み込んでも、本体とつながりませんでした）

### v1.0.5.15（2026-11-12）

拡張機能 1.0.5.7 と合わせてお使いください（拡張機能は Chrome ウェブストアから自動で更新されます）。v1.0.5.14 は配布していないため、その内容もここに含めています。

**新しくできるようになったこと**

- 過去の会話をまとめて取り込む無料アドオン「ASA / AI Export Converter」を公開しました。各 AI の公式エクスポートを読み込み、選んだ会話を保存します（有料版の ASA でお使いいただけます）
- ChatGPT の表やグラフ、ボタンなどを組み合わせた回答（カード形式）を、画面の見た目に近い形で HTML / PDF に残すようにしました
- 数式を、画面と同じようにきれいに描くようにしました（HTML / PDF）
- PDF を HTML と同じ見た目で作るようにしました。Windows に標準で入っている Microsoft Edge を使います
- 検索で出てくる画像を、各サービスの画面と同じ並べ方で保存するようにしました。複数の画像は、正方形のタイルではなく、行の幅をそろえて並べます
- 題名の無い一時チャットに、最初に送ったメッセージから名前を付けるようにしました
- 長い会話や画像の多い会話も、分けて受け取ることで確実に保存できるようにしました

**直した不具合**

- ChatGPT の新しい画面で、保存やキャプチャモードが動かなくなっていたのに対応しました
- ChatGPT で、画像が 1 回の保存で 20 枚までしか残らなかったのを直しました
- ChatGPT で、Python で描いたグラフの画像が保存されないことがあったのを直しました
- ChatGPT で、ログインした状態で開いた共有ページを、全部の発言と画像付きで保存できるようにしました
- ChatGPT で、検索と画像生成を一緒に使った回答の画像が 3 回保存されていたのを直しました
- ChatGPT の一時チャットで、作り直す前の古い回答も残っていたのを直しました
- Claude の新しい図やグラフが、保存物から消えていたのを直しました
- Gemini の新しいチャットで、キャプチャモードが始まらなかったのを直しました
- Gemini で、商品の画像が別の商品に付く・「次に聞けること」の候補や「2 / 2」の表示が本文に混ざる不具合を直しました
- 画面から読み取って保存する時に、太字・番号付きの箇条書き・見出しが崩れていたのを直しました
- 種類の表示が間違っている画像や、珍しい形式の画像が「[画像]」になっていたのを、表示できる画像なら保存するようにしました
- オートリカバリーの記録に、アップロードした画像や生成画像も入れるようにしました
- 自分がアップロードした画像を、決まった大きさの枠に収め、PDF では右に寄せて表示するようにしました
- PDF で、ギリシャ文字などが不自然な幅で印刷されていたのを直しました
- 同梱の説明書に、作者の連絡先（メールアドレス）と製品ページ、「無料版と有料版」の節を加えました。無料版の zip には、テキスト形式の説明書（`readme.txt`）も同梱しています

### v1.0.5.13（2026-08-16）

- 更新のお知らせに「GitHub」の入手先を追加しました。これまではストア（BOOTH / Lemon Squeezy）の購入履歴しか出ず、GitHub から入れた方の行き先がありませんでした
  - このお知らせを描くのは受け取る側のバージョンです。GitHub のボタンが出るのは、このバージョンを入れたうえで次の更新を受け取った時からです
- 更新の確認が途中で失敗した時に、原因が記録として残るようにしました（これまでは何も残さず終了していました）

### v1.0.5.12（2026-08-16）

- PDF で **太字が反映されない**不具合を修正しました（記号がそのまま消えていました）
- PDF で、自分が添付した画像が画像として描かれるようになりました（以前は画像を表す長い文字列が本文に出ることがありました）
- 引用（黒板のような縦線が付く部分）の表示を整えました
  - 縦線が行ごとに途切れていたのを、まとまりごとの 1 本にしました
  - 縦線が見出しの 1 文字目に重なる問題を解消しました
  - 引用の文字色が薄すぎて読みにくかったのを、本文と同じ濃さにしました（HTML / PDF 共通）
- 段落の途中に余分な改行が入ることがあったのを修正しました
- AI が生成した画像を縦に並べて表示するようにしました（横並びで切れることがありました）

### v1.0.5.11（2026-08-11）

- セットアップの案内文を整理しました（配布版では行われない「依存関係のインストール」の記載を削除し、確認画面を 1 つにまとめました）
- 完了画面に、すでに拡張機能を導入済みの場合はそのまま終了してよいことを明記しました

### v1.0.5.10（2026-08-09）

- タグの並び順が正しく保存されなかった不具合の修正

### v1.0.5.9（2026-08-09）

- 更新（新しいバージョンへの入れ替え）時に、タグや保存設定がそのまま引き継がれるようになりました
- 既定の保存先をアプリフォルダの外に変更しました（更新やアンインストール時に保存済みの会話が巻き込まれないように）
- zip を同名フォルダに展開すると二重フォルダになる問題を防ぐため、展開フォルダ名にバージョンを含めました
- セットアップ完了画面と設定画面に、現在のバージョンを表示するようにしました
- リアルタイムキャプチャ中の小窓の幅が伸びていく問題を修正しました

（これより前のバージョンの履歴は記録していません）

---

## Chrome 拡張機能

「ASA Bridge for ChatGPT / Claude / Gemini」の履歴です。バージョンは Chrome の「拡張機能」ページで確認できます。

### ChatGPT 版・Gemini 版 1.0.5.8 / Claude 版 1.0.5.9（2026-12-20）

本体の今回の更新（ChatGPT 版 v1.0.5.17、Claude 版・Gemini 版 v1.0.5.16）と同時の更新です。

**3 版共通**

- 保存できない部品（ChatGPT の動かして見る図、Gemini の Canvas など）を黙って消したり URL の文字のまま残したりせず、その場所に「[この部分は保存できませんでした]」を残すようにしました

**ChatGPT 版**

- プロジェクト内の会話を保存すると「会話の転送に失敗しました」になっていたのを直しました
- プロジェクト内の会話で、自分が送った画像が保存されなかったのを直しました
- プロジェクト内の会話を保存する時、プロジェクト名も本体へ送るようにしました。設定の題名の「プロジェクト」と「プロジェクト名のサブフォルダを作成して保存」が使えます
- 本体の入手先の案内から Lemon Squeezy を外しました（BOOTH と GitHub の無料版の 2 つになります）

**Claude 版**

- 画面から読み取って保存する時（シークレットチャットやキャプチャモードなど）、文中の数式が `\(D \geq 0\)` のような記号のまま残っていたのを直しました

**Gemini 版**

- 画面から読み取って保存する時（一時チャットやキャプチャモードなど）、回答の下に自分の質問文が重なって入っていたのを直しました
- 本体の入手先の案内から Lemon Squeezy を外しました（BOOTH と GitHub の無料版の 2 つになります）

### 1.0.5.8（2026-12-04）— Claude 版のみ

- Claude の画面で、ASA のボタンが出なくなっていたのを直しました。Claude の画面の作りが変わったためです
- 本体の入手先の案内から Lemon Squeezy を外しました（BOOTH と GitHub の無料版の 2 つになります）

### 1.0.5.7（2026-11-12）

本体 v1.0.5.15 と同時の更新です。保存の改善の多くは、上の本体 v1.0.5.15 の節にまとめています。

**3 版共通**

- 長い会話や画像の多い会話を、分けて本体へ送るようにしました
- 数式を、本体がきれいに描ける形で送るようにしました
- 古い本体と組み合わせた時に、金額やファイルの場所の表記に余分な「\」が付かないようにしました

**Claude 版**

- `claude.ai/code` の画面で、ASA のボタンが押せなかったのを直しました
- 横の列やパネルがボタンに重なる時は、ボタンを入力欄の反対側へ移すようにしました。ボタンの高さも入力欄の真ん中にそろえました

**Gemini 版**

- 一時チャットなど題名の無い会話で、画面横の一覧にある別の項目を題名にしていたのを直しました

### 1.0.5.6（2026-10）

**3 版共通**

- 本体（ASA）が入っていない PC で拡張機能だけを入れた時に、本体の入手先を案内するようにしました。これまでは保存ボタンを押しても何も起きませんでした
- ツールバーのアイコンを押した画面に、本体の入手先（BOOTH / Lemon Squeezy / GitHub 無料版）を載せました
- 本体の起動を待つ時間を延ばし、起動が遅いだけの時に「接続できませんでした」と出にくくしました

### 1.0.5.5（2026-08）

**ChatGPT 版**

- 同じ会話で自分がアップロードした画像が複数ある時、2 枚目以降が保存物から消えることがあったのを直しました

**Claude 版**

- Claude が出す図が、PDF で絵にならなかったのを直しました

### 1.0.5.4（2026-08-14）

**3 版共通**

- 会話の一部が保存物から丸ごと抜け落ちることがある不具合を修正しました
  - ChatGPT では、AI が考え込んでから画像を返した場合（「Worked for 1m 38s」などが出る形）に、その回答が発言ごと消えていました
  - Claude / Gemini では、取り込めなかった発言を黙って捨てていました。捨てた件数を記録に残すようにしたので、今後同じことが起きた時に気づけます

### 1.0.5.3（2026-07-09）

**3 版共通**

- ツールバーの拡張機能アイコンを押すと「保存」「設定」ボタンが出るようになりました。会話画面に小窓（ウィジェット）が出ていない状況でも操作できます
- 対象のサービス以外のページでアイコンを押した時に、案内を表示するようにしました
- ストア掲載の説明文を更新しました（拡張機能だけでは動作せず、本体アプリが必要であることを明示）

**ChatGPT 版**

- 共有ページ（`/share/`）の保存に対応しました
- 画像が保存物から抜け落ちる不具合をまとめて修正しました。1 回のプロンプトで複数枚生成した時に選ばなかった候補画像も保存し、画像が表示される前に保存した場合の取りこぼしも防ぎます
- グラフを取得して PDF に忠実に描画するようにしました
- ショッピングの商品カルーセルを、横並びのカードとして保存するようにしました
- 複数の画像を、均一な正方タイルの格子で並べて表示するようにしました（HTML / PDF 共通）
- 無料版の広告が会話に挟まると、広告より後の発言が保存されなかった不具合を修正しました
- グループチャットで、他の参加者が添付した画像を実際に表示するようにしました。発言も送信者名付きのブロックに整えています
- 保存ボタンを押した時に一時的に固まる問題を解消しました
- 取得に時間がかかっている間、処理中であることを示す表示を出すようにしました

**Claude 版**

- 共有ページ（`/share/`）の保存に対応しました
- `claude.ai/code`（コード画面）の会話保存に対応しました。この画面にも小窓（ウィジェット）を表示します。なお、この画面はつくりの都合でキャプチャモードが使えないため、該当ボタンは無効表示にしています
- 図（SVG / Mermaid など）を画像として出力に埋め込むようにしました
- 対話型グラフを全タブ分取得し、それぞれ画像として埋め込むようにしました
- ネット上の引用画像を取得し、インターネットに繋がっていなくても見られるよう HTML に埋め込むようにしました
- 複数の画像を、均一な正方タイルの格子で並べて表示するようにしました（HTML / PDF 共通）
- 取得に時間がかかっている間、処理中であることを示す表示を出すようにしました

**Gemini 版**

- 共有ページの保存で、AI の返答や生成画像が抜け落ちる不具合を修正しました。保存タイトルの文字化けもあわせて解消しています
- コード実行で作られたグラフ画像が、保存物で灰色の箱や URL 文字になっていた不具合を修正しました
- ショッピング結果を全形式（HTML / md / txt / PDF）で見やすく整えました。一部のアカウントで画像・商品名・価格がまとめて抜け落ちる不具合も修正しています
- ウェブ引用の画像を出力に埋め込み、出典表示・配置・表示サイズ・説明文を整えました
- 数式を読みやすい形で描画するようにしました
- 引用部分の見た目を、サイト上の表示に合わせました
- 複数の画像を、均一な正方タイルの格子で並べて表示するようにしました（HTML / PDF 共通）

（これより前のバージョンの履歴は記録していません）

---

<a id="en"></a>
[日本語](#jp) ・ **English**

# Changelog

Release history for AI Session Archiver (ASA). ASA has two parts — the **Windows app** and the **Chrome extension** — so they are listed separately. Their version numbers advance independently.

- **App:** updated by replacing your install with a newer download from the store (BOOTH) or from GitHub Releases.
- **Extension:** updated automatically by the Chrome Web Store. Nothing to do on your side.

---

## Windows App

Unless noted otherwise, the same for all three editions (ChatGPT / Claude / Gemini).

### ChatGPT edition v1.0.5.17 / Claude and Gemini editions v1.0.5.16 (2026-12-20)

Use together with this round's extension update (ChatGPT and Gemini 1.0.5.8, Claude 1.0.5.9). The extension updates itself from the Chrome Web Store.

**All three editions**

- When saving from what is shown on the page (temporary chats, capture mode and so on), code in Markdown output was not wrapped in ``` and could not be told apart from the text
- An ASA started automatically for the add-on's import closed itself after a while even when it was also being used for normal saves

**ChatGPT and Claude editions**

- A project name containing "/", ":" or similar characters no longer creates extra folder levels for the project folder

**Claude and Gemini editions** (already in ChatGPT edition v1.0.5.16)

- When you drop another AI's export on the add-on's import page and that AI's ASA is too old (v1.0.5.14 or earlier), you now get a request to update it instead of an error
- Removed Lemon Squeezy from where to get the update in the update notice (BOOTH and GitHub remain)
- The download zip no longer includes the extension. Install it from the Chrome Web Store (loading the bundled copy by hand could not connect to the app)

### v1.0.5.16 (2026-12-04) — ChatGPT edition only

This update is for the ChatGPT edition only. v1.0.5.15 is still the latest for the Claude and Gemini editions.

- Fixed saving that stopped partway and never finished for conversations with answers that combine tables, charts, buttons and so on (card-style answers). This started with the Microsoft Edge update in late November 2026
- Parts ASA cannot draw (such as ChatGPT's interactive diagrams) are no longer dropped or saved as meaningless text. A "could not be saved" notice and the site's own description are kept in their place (HTML / PDF / Markdown / text)
- When you drop another AI's export on the add-on's import page and that AI's ASA is too old (v1.0.5.14 or earlier), you now get a request to update it instead of an error
- The download zip no longer includes the extension. Install it from the Chrome Web Store (loading the bundled copy by hand could not connect to the app)

### v1.0.5.15 (2026-11-12)

Use together with extension 1.0.5.7 (the extension updates itself from the Chrome Web Store). v1.0.5.14 was never released, so its changes are included here.

**New**

- Released the free add-on "ASA / AI Export Converter", which bulk-imports past conversations. It reads each AI service's official export and saves the conversations you pick (works with the paid edition of ASA)
- ChatGPT answers that combine tables, charts, buttons and so on (card-style answers) are now kept in HTML / PDF close to how they look on screen
- Math is now drawn neatly, as on screen (HTML / PDF)
- PDFs are now made with the same look as the HTML, using Microsoft Edge (preinstalled on Windows)
- Images from web searches are now laid out the way each service shows them. Several images are lined up in rows of even width instead of square tiles
- Untitled temporary chats are now named from the first message you sent
- Long conversations and conversations with many images are now received in parts, so they save reliably

**Fixed**

- Saving and capture mode stopped working on ChatGPT's new screen; this is now supported
- ChatGPT: only the first 20 images were kept in one save
- ChatGPT: chart images drawn with Python were sometimes not saved
- ChatGPT: share pages opened while logged in are now saved in full, with every message and image
- ChatGPT: in answers that used search and image generation together, the image was saved three times
- ChatGPT temporary chats: the old answer was kept alongside the regenerated one
- Claude: new diagrams and charts were missing from saved files
- Gemini: capture mode did not start in a new chat
- Gemini: product images were attached to the wrong product, and "what to ask next" suggestions or the "2 / 2" label were mixed into the text
- When saving by reading the screen, bold text, numbered lists and headings were broken
- Images with a wrong type label or in less common formats became "[画像]"; any image the browser can display is now saved
- The auto-recovery record now includes uploaded and generated images
- Images you uploaded are now fitted to a fixed frame, and right-aligned in PDF
- PDF: Greek letters and similar characters were printed at an odd width
- The bundled manual now includes the author's contact address (email), the product page, and a "Free and Paid Editions" section. The Free Edition zip also ships a plain-text manual (`readme.txt`)

### v1.0.5.13 (2026-08-16)

- The update notice now offers GitHub alongside the stores. It previously listed only BOOTH and Lemon Squeezy purchase histories, which left anyone who installed from GitHub without a destination
  - The notice is drawn by the version that receives it, so the GitHub button appears once you are on this version and the next update arrives
- When the update check fails part way through, the reason is now written to a log instead of the check ending silently

### v1.0.5.12 (2026-08-16)

- Fixed bold text being dropped from PDF output (the markers simply vanished)
- Images you attached are now drawn as images in PDF output; previously a long string standing in for the image could appear in the body text
- Tidied up how quotes are drawn
  - The rule beside a quote is now one line per block instead of one per line of text
  - The rule no longer runs through the first character of a heading
  - Quoted text was too faint to read comfortably and now matches the body colour (HTML and PDF)
- Fixed a stray line break appearing in the middle of a paragraph
- AI-generated images are now stacked vertically; side by side they could be cropped

### v1.0.5.11 (2026-08-11)

- Reworded the installer prompts: dropped the dependency-installation notice that never applied to the packaged build, and merged two confirmations into one
- The completion screen now says you can skip the store when the extension is already installed

### v1.0.5.10 (2026-08-09)

- Fixed an issue where the selected tag order was not saved correctly

### v1.0.5.9 (2026-08-09)

- Settings (tags, save preferences, etc.) now carry over when you update to a new version
- The default save folder moved outside the app folder, so your saved conversations are never affected by updates or uninstalls
- The extracted folder name now includes the version number, preventing accidental nested folders when extracting over an old install
- The setup completion screen and the settings screen now show the current version
- Fixed the realtime capture window growing wider as text streamed in

(History before this version is not recorded)

---

## Chrome Extension

For "ASA Bridge for ChatGPT / Claude / Gemini". You can check the installed version on Chrome's Extensions page.

### ChatGPT and Gemini 1.0.5.8 / Claude 1.0.5.9 (2026-12-20)

Released together with this round's app update (ChatGPT edition v1.0.5.17, Claude and Gemini editions v1.0.5.16).

**All three editions**

- Parts that cannot be saved (such as ChatGPT's interactive diagrams or Gemini's Canvas) are no longer dropped or left as a bare URL. A "could not be saved" notice is kept in their place

**ChatGPT edition**

- Saving a conversation inside a project failed with "Couldn't transfer the conversation"
- Images you sent in a conversation inside a project were not saved
- The project name is now sent to the app when saving a conversation inside a project, so the "Project" title part and "Create project-named subfolder under each format" work
- Removed Lemon Squeezy from where to get the app (BOOTH and the free GitHub edition remain)

**Claude edition**

- When saving from what is shown on the page (incognito chats, capture mode and so on), inline math stayed as raw text such as `\(D \geq 0\)`

**Gemini edition**

- When saving from what is shown on the page (temporary chats, capture mode and so on), your question was repeated under the answer
- Removed Lemon Squeezy from where to get the app (BOOTH and the free GitHub edition remain)

### 1.0.5.8 (2026-12-04) — Claude edition only

- Fixed the ASA button no longer appearing on Claude after a change to Claude's page
- Removed Lemon Squeezy from where to get the app (BOOTH and the free GitHub edition remain)

### 1.0.5.7 (2026-11-12)

Released together with app v1.0.5.15. Most of the saving improvements are listed under app v1.0.5.15 above.

**All three editions**

- Long conversations and conversations with many images are now sent to the app in parts
- Math is now sent in a form the app can draw neatly
- With an older app, amounts and file paths no longer get an extra "\"

**Claude edition**

- The ASA button could not be clicked on `claude.ai/code`
- When a side column or panel covers the button, it now moves to the other side of the input box. The button is also vertically centered on the input box

**Gemini edition**

- In untitled conversations such as temporary chats, another item from the side list was taken as the title

### 1.0.5.6 (2026-10)

**All three editions**

- If only the extension is installed on a PC without the ASA app, it now tells you where to get the app. Previously, pressing the save button did nothing
- The screen that opens from the toolbar icon now lists where to get the app (BOOTH / Lemon Squeezy / GitHub Free Edition)
- The extension now waits longer for the app to start, so a slow start is less likely to show "could not connect"

### 1.0.5.5 (2026-08)

**ChatGPT edition**

- When you uploaded several images in one conversation, the second and later ones could be missing from the saved file

**Claude edition**

- Diagrams from Claude were not drawn as pictures in PDF

### 1.0.5.4 (2026-08-14)

**All three editions**

- Fixed parts of a conversation going missing from the saved file
  - On ChatGPT, an answer that arrived after a spell of thinking ("Worked for 1m 38s" and the like) and consisted only of images was dropped along with its whole turn
  - On Claude and Gemini, messages that could not be read were discarded silently. The count is now recorded, so the next occurrence is visible

### 1.0.5.3 (2026-07-09)

**All three editions**

- Clicking the extension icon in the toolbar now opens a popup with Save and Settings buttons, so you can still operate ASA when the on-page widget isn't showing
- The popup now shows a short explanation when you click it on a page that isn't a supported service
- Updated the store listing text to state up front that the extension needs the desktop app to work

**For ChatGPT**

- Added support for saving shared pages (`/share/`)
- Fixed a group of issues where images went missing from saved output — alternate images from a multi-image generation are now kept, and images are no longer lost when you save before they finish rendering
- Charts are now captured and drawn faithfully in PDF output
- Shopping carousels are now saved as a row of product cards
- Multiple images are laid out as a grid of uniform square tiles (HTML and PDF)
- Fixed messages after an inline free-plan ad being cut from the saved conversation
- Images attached by other people in group chats are now shown, and each message is formatted as a block with the sender's name
- Fixed the brief freeze when pressing the save button
- A progress indicator now appears when fetching takes longer than usual

**For Claude**

- Added support for saving shared pages (`/share/`)
- Added support for saving conversations on `claude.ai/code`, including the on-page widget. Capture mode cannot work on that screen by design, so its button is shown disabled there
- Diagrams (SVG, Mermaid, and similar) are now embedded in the output as images
- Interactive charts are captured across all their tabs and embedded as images
- Cited images from the web are downloaded and embedded into the HTML, so they still display offline
- Multiple images are laid out as a grid of uniform square tiles (HTML and PDF)
- A progress indicator now appears when fetching takes longer than usual

**For Gemini**

- Fixed AI replies and generated images going missing when saving a shared page, and fixed garbled characters in the saved title
- Fixed charts produced by code execution appearing as a grey box or a raw URL in saved output
- Cleaned up how shopping results are saved across all formats (HTML / md / txt / PDF), and fixed images, product names, and prices being dropped entirely on some accounts
- Cited images from the web are embedded in the output, with tidied source labels, placement, sizing, and captions
- Formulas are now rendered in a more readable form
- Quoted passages now match how they look on the site
- Multiple images are laid out as a grid of uniform square tiles (HTML and PDF)

(History before this version is not recorded)
