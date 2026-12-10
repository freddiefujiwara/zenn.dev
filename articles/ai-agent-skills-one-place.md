---
title: "複数のAIエージェントで使うスキルを一元管理し、テストも追加しました"
emoji: "🧰"
type: "tech"
topics: ["ai", "Muse", "個人開発"]
published: true
published_at: 2026-12-06 12:00
---

この記事は、個人ブログに掲載した記事の転載です。

https://freddiefujiwara.com/blog/1hMLYBvlYSYycbFtzNlMgPVvGj-QxCbdVbwXfh8F1pkI

[Muse](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/)で使っていたスキルを、[ChatGPTのDot](https://help.openai.com/ja-jp/articles/20001530-getting-started-with-your-dot)でも使いたくなりました。ClaudeやGeminiを試すたびに、どこから入れたかを調べ直すのも手間です。そこで、公開スキル17件を一つの一覧にまとめ、READMEとインストーラーがその一覧を使うようにしました。スキルを追加したときに一覧がずれないよう、テストも入れています。

入手先はばらばらです。GitHubのリポジトリから取るものもあれば、配布ZIPから必要なフォルダだけ抜き出すものもあります。入れ方まで環境ごとに違うので、使うスキルの一覧だけは共通にしました。

入手先と入れ直す手順は、GitHubの[skillsリポジトリ](https://github.com/freddiefujiwara/skills)に置いています。

## そもそも、AIのスキルとは何か

私がここで言うスキルは、AIに何度も頼む仕事の手順書です。SKILL.mdに、どんな依頼で使うか、何を先に確認するかを書きます。参考資料やスクリプトが必要なら、同じフォルダに入れておきます。

たとえば、[自作のlocal-song-reel](https://github.com/freddiefujiwara/local-song-reel)は、街歩きの動画からオリジナル曲と歌詞テロップ付きのリールを作るスキルです。歌詞案は先に見せてもらい、私がOKを出してから曲を作ります。最後に、選んだ曲の歌い出しにテロップを合わせます。この順番を書いておくと、頼むたびに「曲はまだ作らないで」と伝えずに済みます。

同じ手順書を渡しても、AIの返答や仕上がりは毎回変わります。曲を生成するサービスのアカウントと、動画を扱える環境も別に必要です。

## スキル本体はそれぞれの公開元に置く

自作の公開スキルは、それぞれのリポジトリに置いています。ほかの方の公開スキルは、出典とライセンスが分かる形で取り込みます。インストーラーが扱う17件には、非公開のスキルやサービスの標準スキルは含めていません。

設定ファイルをGitで管理して、新しい環境で入れ直すのと似ています。ここにあるのは、スキル本体のコピーではなく、何をどこから揃えるかの記録です。

## READMEとインストーラーで、同じ一覧を手書きしない

READMEに新しいスキルを書いても、インストーラーに追加し忘れると、そのスキルは入りません。逆にインストーラーだけ更新すると、実際に何が入るかをREADMEで確認できなくなります。

そこで、編集する一覧を[skills.jsonに一本化](https://github.com/freddiefujiwara/skills/blob/main/skills.json)しました。スキルごとに名前と用途、公開元、取得するファイルや配布パックを記録します。

READMEは名前・用途・公開元を表にし、インストーラーは同じ項目から取得先を読みます。READMEで自動生成するのは表だけです。説明や導入手順は、今までどおり手で直せます。

公開元のページと、インストーラーが取りに行く先は別です。たとえばlocal-song-reelは、READMEから公開元を開けますが、インストーラーは特定のコミットを指定してファイルを取ります。この方式が17件のうち3件。残り14件は5つの配布ZIPから取り出します。ZIPは取得したファイルのSHA-256を記録値と照合し、ライセンス文は公開元から別に取得します。この照合で分かるのは、ZIPが記録した内容と一致するかどうかです。将来もすべてのファイルが同じことや、内容の安全性までは保証しません。

## インストーラーがやること

実行するのはinstall.shですが、実際の処理はinstall.pyに書いています。シェル版とPython版を別々に直す必要はありません。スキルに付属するスクリプトは配置するだけで、インストール時には実行しません。

Museには、取得したスキルをフォルダのまま置きます。Dot用のZIPも同じ17件から作れます。ZIPに入れるSKILL.mdの先頭では、説明を整え、環境によって使える機能が違うことを追記しています。

## スキルを1件追加するときにやること

公開元と利用条件を確認したら、skills.jsonに1件足します。./install.sh --update-readme で表を作り直し、skills.jsonとREADMEの差分を同じプルリクエストに入れます。

表を作り直し忘れたら、GitHub Actionsの ./install.sh --check-readme が不一致を検出します。スキルをダウンロードしたりAIを動かしたりしなくても、この更新漏れは見つけられます。

## 18件のテストで確かめたこと

カタログとインストーラーにPythonのテストを18件追加しました。同名のスキルをカタログに二重登録できないことや、既存のフォルダやZIPを黙って上書きしないことを確認しています。Claude Web向けのZIPには対象のスキルと付属ファイルだけが入ります。Claude Code向けは決まった場所に配置し、明示して入れ直すときだけ旧版をバックアップします（[Claude Codeの直接導入を追加したPR](https://github.com/freddiefujiwara/skills/pull/6)）。テストとは別に、実際の配布元からダウンロードし、一時環境で17件分のZIPとフォルダの中身も確認しました。

たとえばlocal-song-reelが歌詞の確認を待ってから曲を作るかは、インストーラーのテストでは分かりません。Sunoとの連携や、投稿文・動画が実際に使えるかも、スキルに仕事を頼んで確かめる必要があります。

## 次に1件追加するとき

最初は、MuseのスキルをDotでも使いたいだけでした。作ってみて便利だったのは、次にスキルを増やすとき、まずskills.jsonを開けばいいことです。

別の環境を使い始めたときにも、入れていたスキルと入手先を、そこからたどれます。

## 環境別のインストール方法

Muse・Claude Code・Gemini CLIはコマンドでファイルを配置できます。DotはチャットでGitHubのURLを渡して登録を頼めます。Claude WebとGemini Webは、各サービスの画面から1件ずつ取り込みます。

コマンドを使う場合は、[GitHubのskillsリポジトリ](https://github.com/freddiefujiwara/skills)をクローンし、そのフォルダで実行します。Python 3とcurlが必要です。

```bash
git clone https://github.com/freddiefujiwara/skills.git
cd skills
./install.sh --list
```

./install.sh --list は、インストールの対象を表示するだけです。この時点ではダウンロードしません。

### Muse：フォルダに配置する

```bash
./install.sh --target muse
```

既定では ~/workspace/custom-skills に入ります。別の場所に入れるなら SKILLS_DIR を指定します。同名のスキルは残ります。入れ直す場合だけ --replace を付けると、古いものをバックアップしてから置き換えます。

### ChatGPTのDot：GitHubのURLを貼って登録を頼む

Dotとのチャットに「[https://github.com/freddiefujiwara/skills](https://github.com/freddiefujiwara/skills) の公開スキルを登録してください」と送ります。私のDotでは、すでにあった1件を残して16件が入り、カタログの17件が揃いました。自分でZIPを用意する必要はありません。

ZIPで渡したい場合は、同じPython環境にPyYAMLを入れてから、次のコマンドを使います。

```bash
./install.sh --target dot
```

作成した dot-skills.zip をDotとのチャットに添付して、登録を頼みます。コマンドでできるのはZIPの作成までです。Museへの配置とZIP作成を一度に済ませたいなら、--target both を使います。

### Claude：Web版は1件ずつ、Claude Codeはフォルダで

```bash
./install.sh --target claude
```

claude-skills/ に1スキルずつZIPができます。たとえば local-song-reel.zip には local-song-reel/SKILL.md と付属ファイルが入ります。Claude Webで「Customize → Skills → ＋ → Create skill → Upload a skill」と進み、必要なZIPを1個ずつ選びます。既存の出力先は上書きしません。[Claude Webの公式手順](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

```bash
./install.sh --target claude-code
```

Claude CodeならZIPは不要です。このコマンドで ~/.claude/skills/ に直接配置します。同名は既定で残し、--replace を付けたときだけバックアップして入れ直します。プロジェクト専用にする場合は CLAUDE_CODE_SKILLS_DIR にそのプロジェクトの .claude/skills を指定します。[Claude Codeの公式手順](https://code.claude.com/docs/en/skills)。

### Gemini：CLI版はフォルダで、Web版は1件ずつ

```bash
./install.sh --target gemini-cli
```

17件を ~/.gemini/skills/ に直接配置します。同名のスキルは残し、--replace を付けたときだけバックアップして入れ直します。Gemini CLIを開いているなら、/skills reload で読み直して、/skills list で確認できます。

1件だけ欲しい場合は、Gemini CLIから直接入れられます。local-song-reelの場合はこうです。

```bash
gemini skills install https://github.com/freddiefujiwara/local-song-reel.git
```

GeminiのWeb版では「カスタマイズ → スキル → 作成 → アップロード」と進み、1件ずつ取り込みます。たとえば、Claude向けに作った local-song-reel.zip か、展開した local-song-reel フォルダを選びます。付属ファイルが不要なら SKILL.md 単体でも取り込めます。17件入りの dot-skills.zip を使う手順ではありません。外部につなぐスクリプトなど、Web版では使えないものもあります。[Gemini CLIの公式手順](https://geminicli.com/docs/cli/skills/)・[Gemini Webの公式手順](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DDesktop&hl=ja)。

ClaudeとGeminiは、17件すべてを登録して動かしたわけではありません。使いたいものを1件入れて、まずは短い依頼で試すのがいいと思います。

スキル一覧と導入手順： [https://github.com/freddiefujiwara/skills](https://github.com/freddiefujiwara/skills)
