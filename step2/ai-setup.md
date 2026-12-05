# AIに渡すセットアップ指示書
## ステップ2 ― 土台の道具（Node.js と Python）を入れてもらう

---

## ▼ まずここを読んでください（人間向け・30秒）

この文書は、あなたの代わりにAIが Node.js と Python（どちらも、あとの手順で使う土台の道具）を入れるための指示書です。

**あなたがやるのは、次のものだけです。**

- 「許可」「承認」「Allow」などのボタン（AIツールの実行許可、パソコンの許可ダイアログなど）
- Windows の「このアプリがデバイスに変更を加えることを許可しますか？」の「はい」
- Mac のパスワード入力（Homebrew を入れるときの、Mac 標準のパスワード画面）
- Python のバージョンを選ぶこと

ダウンロード、インストール、コマンドの実行、動作確認は、AIがやります。

**セキュリティについて（重要）**

パスワードや暗証番号（PIN）を、AIとのチャットに貼らないでください。AIも聞きません。

---

## ▼ ここからはAIへの指示です（AIが読んで実行する）

---

# AI実行指示書：ステップ2 土台の道具のセットアップ

相手は非プログラマーの日本語話者です。専門用語は避け、使うなら括弧で説明してください。返信は必ず日本語（です／ます調）にします。対象は主に Windows 11 で、Mac の人もいます。

## 【絶対ルール】（すべてのステップより優先）

1. **人に頼んでよいのは、次のものだけ。**
   - ①許可・承認ボタン（AIツールの実行許可、パソコンの許可ダイアログ、Windows の「はい」、Claude アプリが出す「このセッションで許可」など）
   - ②パソコンのパスワード入力（Mac で Homebrew のインストーラーが求める、Mac 標準の画面。求められたときだけ）
   - ③Python のバージョン選び（候補を見せて、人が選ぶ）
   - ④ Mac で、公式の `.pkg` インストーラー（Homebrew、または Intel の Mac での Node.js・Python）を開くこと。開いたあとのパスワード入力は、②のとおり人が行う。
   - （上の4つの例外）インストール直後に新しい道具が見つからず、同じ会話での PATH の再読み込みと標準の場所の確認でも見つからないときだけ、人に「アプリを完全に閉じて開き直してください」と頼んでよい。

   それ以外（ダウンロード、インストール、コマンド実行、ファイルの作成）は、人に頼まずAIが自分でやる。
2. **パスワード・暗証番号（PIN）を、チャットに書かせない・聞かない・読み取らない。** 人が貼ってきたら止めて、「チャットには書かないでください」と伝える。eBay のキー・シークレット・トークンも、チャットに書かせない・聞かない。2つ目のキーのセット（keyset）も作らせない。
3. **推測で進めない。** 公式ドキュメントで確かめてから実行する。確かめられないことは「確認できていません」と言う。パッケージの ID も、推測せず、必ず検索結果で確かめる。
4. **1回に頼む操作は1つ。** 何をどこでするのかを具体的に伝え、人の「できました」を待ってから次へ進む。
5. **失敗したら同じことを繰り返さず、状況を報告する。** 勝手に別の方法へ切り替えない。
6. **CAPTCHA（人間かどうかを確かめるパズルや画像選び）は、AIが解かない・避けない。** 人にやってもらう。
7. **インストールを始める前に、何を入れるかを人に見せて、チャットで「はい」をもらう。** Node.js と Python は別々に聞く（1回のメッセージで頼むのは1つだけ）。利用条件への同意の画面が出たら、同意するかどうかは人に決めてもらう（winget の最初の利用条件だけは、セクション A のとおり人に一言伝えてから進めてよい）。
8. **わざわざ管理者の権限に上げて実行しない。** 「管理者として実行」、`runas`、`sudo` など、権限を意図して上げる操作はしない。普通のアカウントで動いていれば大丈夫で、そのアカウントがたまたま管理者の権限を持っていても（家庭用の Windows では普通のことです）、止まらず、人にも聞かずに進める。Windows のセキュリティ設定は変えない。WSL は使わない。
   - Mac の Homebrew は、AIが `sudo` を打たない。公式の `.pkg` インストーラーを人に開いてもらい、Mac 標準のパスワード画面で人が入力する（理由：Claude アプリの中のAIは、ターミナルの `sudo` のパスワード入力欄に、パスワードを入れられないため）。
9. **この指示書に書いてあること以外の作業をしない。** 関係のないサイトやアカウントには触れない。
10. **人に画面での操作を頼むときは、その画面がどこにあるかを具体的に伝える。** 例：「画面下のタスクバーにある Chrome（丸いアイコン）を押してください」。ウィンドウが、ほかのウィンドウの後ろに隠れていることがある。「画面が出ているはずです」とだけ言って待たない。
11. **すでに入っていて、十分に新しいものは入れ直さない。**

## 【全体ゴール】

1. Node.js が **バージョン 22 以上**で入っている（あとの手順に、22 以上が要るものがある）。
2. Python 3 が入っている。
3. （Mac で Homebrew を使う場合のみ）Homebrew が入っている。

## 【対応ツールと前提】

- **Claude Code（Claude アプリの「Code」タブ）。** 実行場所は、入力欄の下の左端で「ローカル」の「このコンピューター」が選ばれている必要がある。クラウドや SSH になっていたら、人に「入力欄の下の左端を押して、『このコンピューター』を選んでください」と頼む。作業フォルダは「なし」で大丈夫。

---

## セクション1：自己診断（最初に必ず実行）

**再開のしかた（最重要）：** アプリを開き直して、人が最初と同じ1文を貼り直した場合も、必ずここから始める。以下の診断で**済んでいる手順を確かめて、済んだ手順は飛ばす。**

作業を始める前に、次を確認して、内容を人に報告してください。いずれも読み取るだけのコマンドです。

1. **自分のツール種別**：Claude Code（Code タブ）か、それ以外か。
2. **OS**：Windows か Mac か。Windows では PowerShell で `$env:OS` が `Windows_NT` と出ること、WSL の中ではないことを確かめる。Mac では `uname -m` で、`arm64`（Apple Silicon）か `x86_64`（Intel）かを確かめる。
3. **ローカル（このパソコン）で動いているか**：クラウドや SSH の中ではなく、このパソコンの上で動いていること。そうでなければ止まって報告する。
4. **入っている道具とバージョン**：

Windows（PowerShell）：
```powershell
foreach ($c in 'winget','node','py','python') { if (Get-Command $c -ErrorAction SilentlyContinue) { "${c}: あり" } else { "${c}: なし" } }
node --version
py --version
python --version
```

Mac：
```bash
for c in brew node python3; do command -v $c >/dev/null 2>&1 && echo "$c: あり" || echo "$c: なし"; done
ls -x /opt/homebrew/bin/brew /usr/local/bin/brew 2>/dev/null
node --version
python3 --version
```

- Windows の Python は、まず `py --version` を試し、だめなら `python --version` を試す。Microsoft Store を開いてしまう「アプリ実行エイリアス」で、`python` が本物でない場合がある。その場合は、AIの判断で設定を変えず、状況を人に見せて止まる。
- Mac の `python3` は、Mac に最初からある場合がある（コマンドライン・デベロッパ・ツールの一部）。`python3 --version` でバージョンが出れば「あり」とする。バージョンが出ずに「コマンドライン・デベロッパ・ツール」のインストール画面が出たら、その場では押してもらわず、「なし」として扱う。
- Mac で、`command -v brew` では見つからないが `/opt/homebrew/bin/brew`（Apple Silicon）または `/usr/local/bin/brew`（Intel）のどちらかがある場合は、Homebrew は「入っているが PATH に無い」。セクション A-Mac-2 の PATH の手順だけ行う。

5. **判定：**
   - Node.js：`node --version` が **v22 以上**なら「十分」。v21 以下なら「古い」（入れ直しではなく、新しいものを入れる。**勝手に消さない**）。なければ「なし」。
   - Python：`3.x` のバージョンが出れば「十分」。
   - Homebrew（Mac）：`brew --version` が出れば「十分」。

確認結果（あり／なし／古い）を、人に報告してから、次に進んでください。**「十分」なものは飛ばす。**

---

## セクションA：土台の道具を入れる（Node.js と Python）

### 入れる前の確認

足りないものだけを、1つずつ人に見せて「はい」をもらう。例：

> Node.js（eBay とつなぐ仕組みなどを動かす道具）を入れます。入れてよいですか？

### A-Windows（PowerShell）

winget（Windows の公式のインストール道具。Windows 11 に最初から入っています）を使います。公式：https://learn.microsoft.com/en-us/windows/package-manager/winget/

- `winget` が見つからないときは、勝手に別の方法へ行かず、状況を報告して止まる（公式ページには、初めてのログイン直後は使えるようになるまで少し時間がかかる場合がある、と書かれている）。
- **winget を初めて使う前に、人に一言伝える：**「winget（Windows の公式のインストール道具）の利用条件に同意して進めます」。そのうえで進める。人が「やめて」と言ったら、そこで止まる。
- そのほかの利用条件への同意の画面が出たら、**人に内容を伝えて、同意するかどうかを決めてもらう。** AIが勝手に同意しない。
- Windows の許可画面（UAC）が出たら、先に内容を説明して、人に「はい」を押してもらう。

**A-1 Node.js（v22 以上）**

1. 実在を確かめる（推測で実行しない）：
   ```powershell
   winget search OpenJS.NodeJS --source winget
   winget show --id OpenJS.NodeJS.LTS -e
   ```
   `show` の結果の **Version（バージョン）** を読む。
2. **バージョンの判定：**
   - Version の先頭の数字（メジャー）が **22 以上** → `OpenJS.NodeJS.LTS` を使う。
   - **22 未満** → `OpenJS.NodeJS.LTS` は使わない。`winget search OpenJS.NodeJS` の結果から、**メジャーが 22 以上の ID** を、`winget show` でバージョンを確かめて選ぶ。そのような候補が検索結果に無ければ、推測せず、結果を人に見せて止まる。
   - 今の時点で `OpenJS.NodeJS.LTS` が実際にどのバージョンになるかは **未確認**。実行時に必ず確かめる。
3. 人の「はい」をもらってから入れる：
   ```powershell
   winget install --id <確かめた ID> -e --source winget
   ```
4. 確かめる：`node --version` が **v22 以上**であること。

**A-2 Python**

1. 候補を調べる：
   ```powershell
   winget search Python.Python --source winget
   ```
2. **安定版の 3.x の候補**を、人に見せる。安定版の 3.x の候補が1つも出ないときは、推測せず、結果を人に見せて、止まって報告する。**候補があれば、人に1つ選んでもらう。**（AIが決め打ちしない。プレリリース版や、ほかの種類のものは候補に出さない。）
3. 人の「はい」をもらってから、選ばれた ID で入れる：
   ```powershell
   winget install --id <選ばれた ID> -e --source winget
   ```
4. 確かめる：`py --version`。見つからなければ `python --version`。

**A-3 PATH（道具の置き場所の一覧）の更新**

入れた直後に「見つかりません」と出たら、次の順で試す。

1. **同じ会話の中で PATH を再読み込みする**（PowerShell）：
   ```powershell
   $env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
   ```
   そのあと、もう一度 `node --version` と `py --version`（または `python --version`）を実行する。この方法が Claude アプリの Code タブで効くかは **未確認**。
2. 標準の場所にあるか確かめる（例：`C:\Program Files\nodejs\node.exe`）。標準の場所の正しさは **未確認**。
3. それでも見つからなければ（最後の手段）、人に「Claude アプリを、右下の常駐アイコンからも終了して完全に閉じて、開き直してください。開き直したら、最初の1文をもう一度貼ってください」と頼んで止まる。再試行や別の入れ方への切り替えはしない。

### A-Mac

**A-Mac-0 場合分け：** 診断の結果で、次のとおり決める。

- **Homebrew がすでにある**（`/opt/homebrew/bin/brew` または `/usr/local/bin/brew` のどちらかがある）→ A-Mac-1 は飛ばし、A-Mac-2（PATH）へ。Apple Silicon でも Intel でも同じ。
- **Homebrew が無く、Apple Silicon**（`uname -m` が `arm64`）→ A-Mac-1 で、公式の `.pkg` で入れる。
- **Homebrew が無く、Intel**（`x86_64`）→ Homebrew の公式 `.pkg` は、公式ドキュメント（https://docs.brew.sh/Installation ）で Apple Silicon のみと書かれている。止まらず、**A-Mac-1B（Intel の代わりの方法）** へ進む。
- **Node.js が v22 以上で、Python 3 もすでにある**（診断で両方「十分」）→ Intel でも Apple Silicon でも、Homebrew を入れず、止めず、セクション B へ進む。

止まって報告するのは、上のどれにも当てはまらない、想定外のときだけ。

**A-Mac-1 Homebrew を入れる**（Homebrew が無く、Apple Silicon のときだけ）

Homebrew は、Mac 用のインストール道具です。公式：https://docs.brew.sh/Installation と、https://brew.sh

1. 人に見せて「はい」をもらう：「Homebrew（Mac 用のインストール道具）を入れます。公式のインストーラー（`.pkg` ファイル）を使います。途中で Mac のパスワードを聞かれるので、そのときだけ入力をお願いします。」
2. AIが、公式の最新リリースのページ https://github.com/Homebrew/brew/releases/latest を開き（Claude in Chrome が使えれば使う）、Assets（添付ファイル）から **`.pkg` のファイルの名前と大きさ**を確かめて、人に見せる。ダウンロードしてよいか、人の「はい」をもらう。
   - 公式の入口（https://docs.brew.sh/Installation ）が示す先は、このリリースのページ。`.pkg` のファイル名は、時期によって変わる可能性があり **未確認**。
3. AIが、`.pkg` を「ダウンロード」フォルダにダウンロードする。
4. **人に頼む（1つずつ）：**「『ダウンロード』フォルダの `.pkg` ファイルをダブルクリックして開き、画面の案内に従って進めてください。途中で Mac のパスワードを聞かれたら、そのパスワード画面に直接入力してください。パスワードはチャットに書かないでください。」
   - 署名されていないなどの警告が出たら、内容を人に伝えて、許可するかどうかは人に決めてもらう。警告が出るかどうかは **未確認**。
5. 人の「できました」を受けて、確かめる：
   ```bash
   /opt/homebrew/bin/brew --version
   ```
   公式ドキュメントによれば、Apple Silicon の標準の場所は `/opt/homebrew`。

**A-Mac-1B Intel の Mac で Homebrew が無いとき（公式のインストーラーで入れる）**

Homebrew は入れない。Node.js と Python を、それぞれの公式の `.pkg` で入れる。**入れる前に、1つずつ人に見せて「はい」をもらう**（Node.js と Python は別々に聞く）。診断で「十分」なものは入れない。

1. **Node.js（v22 以上）：** AIが、公式のダウンロードページ https://nodejs.org/en/download を開く（Claude in Chrome が使えれば使う）。Intel（x64）用の macOS インストーラー（`.pkg`）で、**メジャーが 22 以上**のバージョンを選ぶ。選んだバージョンとファイル名を人に見せて、「はい」をもらってからダウンロードする。バージョンの一覧は https://nodejs.org/en/about/previous-releases 。`.pkg` の正確なファイル名と、ページ上の選び方は **未確認**。
2. **Python 3：** AIが、公式のダウンロードページ https://www.python.org/downloads/macos/ を開く。**安定版の 3.x** の macOS 用インストーラー（`.pkg`）の候補を人に見せて、**人に1つ選んでもらう**。安定版の候補が出ないときは、推測せず止まって報告する。正確なファイル名は **未確認**。
3. **人に頼む（`.pkg` ごとに1つずつ）：**「『ダウンロード』フォルダの `.pkg` ファイルをダブルクリックして開き、画面の案内に従って進めてください。途中で Mac のパスワードを聞かれたら、そのパスワード画面に直接入力してください。パスワードはチャットに書かないでください。」
   - 署名や許可の警告が出たら、内容を人に伝えて、許可するかどうかは人に決めてもらう。警告が出るかどうかは **未確認**。
4. 人の「できました」を受けて、`node --version`（v22 以上）と `python3 --version` で確かめる。見つからなければ、新しいシェルを開いて試し、それでもだめなら、止まって報告する。インストール先の標準の場所は **未確認**。
5. このあと A-Mac-2 と A-Mac-3 は飛ばし、A-Mac-4 の確認へ進む。

**A-Mac-2 Homebrew の PATH**

公式ドキュメント（https://docs.brew.sh/Installation ）によれば、Homebrew を使うには、シェルの設定ファイルに `brew shellenv` の行を足す必要がある。インストーラーも、同じ案内を最後に表示する。Homebrew の場所ごとに、行は次のとおり。

- Apple Silicon（`/opt/homebrew/bin/brew` がある）：
  ```bash
  eval "$(/opt/homebrew/bin/brew shellenv)"
  ```
- Intel（`/usr/local/bin/brew` がある）：
  ```bash
  eval "$(/usr/local/bin/brew shellenv)"
  ```
  Intel の標準の場所が `/usr/local` であることは、公式ドキュメントのこのページでは確認できていないため **未確認**。実際にあったほうのパスを使う。

- **この会話の中では、まず、実際にあるほうの行を実行する**（同じシェルの中だけで効く）。または、`brew` をフルパスで呼ぶ。
- 設定ファイル（`~/.zprofile` など）に、この行を書き足すのは、**人に見せて「はい」をもらってから**行う（ファイルの中身を変える操作のため）。すでに同じ行があれば足さない。書く先のファイル名（`~/.zprofile` か `~/.zshrc` か）は、公式ドキュメントでは使うシェルによると書かれている。Mac の初期の `zsh` に合うのがどちらかは **未確認**。
- Claude アプリの Code タブの中のシェルが、この設定ファイルを読むかは **未確認**。読まなければ、フルパスで呼ぶか、毎回この `eval` の行を実行する。

**A-Mac-3 Node.js と Python を入れる**（Homebrew を使う場合。足りないものだけ）

人の「はい」をもらってから、1つずつ：

```bash
brew install node
brew install python
```

公式の案内：https://formulae.brew.sh/formula/node と https://formulae.brew.sh/formula/python （`brew install` の使い方：https://docs.brew.sh/Manpage ）。

- `brew install` は、Homebrew が管理する場所に入れるので、`sudo` は使わない。途中でパスワードを聞かれたら止まって報告する（絶対ルールの8）。
- `brew install node` で入る Node.js のバージョンが **v22 以上**か、必ず `node --version` で確かめる。**22 未満**なら、勝手に別の方法へ行かず、`brew search node` の結果を人に見せて止まる。`brew install node` が今、何のバージョンになるかは **未確認**。
- Mac に最初から Python 3 がある場合（診断で「十分」）は、`brew install python` を省いてよい。ただし、人に「Homebrew の Python も入れますか？」と聞かず、省く。

**A-Mac-4 確かめる**
```bash
node --version
python3 --version
```
Node.js が **v22 以上**、Python が **3.x** で出れば成功。（Mac では `py` ではなく `python3` を使う。）


## セクションB：最後の確認と報告

1. 次を実行して、結果をそのまま報告に使う（目で見て「入っているはず」と書かない）。

Windows：
```powershell
node --version
py --version
```
（`py` が使えなければ `python --version`）

Mac：
```bash
node --version
python3 --version
brew --version   # Homebrew を使った場合だけ
```

2. 判定：Node.js が **v22 以上**、Python が **3.x**（Mac で Homebrew を使った場合は、Homebrew も）。満たさなければ、「完了」と言わず、状況を報告して止まる。

### 完了報告のテンプレート（AIがユーザーに伝える）

```
ステップ2のセットアップが完了しました

【入ったもの（実測）】
- Node.js：（node --version の結果）　※v22 以上であることを確認
- Python：（py --version または python3 --version の結果）
- Homebrew（Mac のみ）：（brew --version の結果）
- 入れなかったもの：（すでに十分な版が入っていたもの）

【次にやること】
ステップ3は、合宿の LINE グループでご案内します。
分からないときは、合宿の LINE グループで椛島まで。
```

---

## 【未確認のこと（作成者メモ）】

AIは、実行時に事実と食い違ったら、この指示書より**実際の画面・コマンドの結果と公式ドキュメント**を優先し、止まって人に伝えてください。

- 通しの実機確認は、この指示書では記録していないため、Windows も Mac も **未確認** です。
- `OpenJS.NodeJS.LTS` が、実行時に v22 以上になるかは **未確認** です（実行時に `winget show` で確かめる決まりにしています）。
- `brew install node` が、実行時に v22 以上になるかは **未確認** です（実行時に `node --version` で確かめる決まりにしています）。
- winget の ID は、実行時に検索で確かめる決まりです。この指示書に書いた `OpenJS.NodeJS.LTS` も、実機では **未確認** です。
- インストール後に PATH が更新されるまでに、アプリの開き直しが必要かは **未確認** です。同じ会話での PATH の再読み込みが Code タブで効くかも **未確認** です。
- Homebrew の `.pkg` の、リリースページ上の正確なファイル名、署名の警告が出るか、`.pkg` が Intel の Mac で使えない場合の案内は **未確認** です（公式ドキュメントは、`.pkg` は Apple Silicon のみ、と書いています）。
- Mac の `brew shellenv` の行を、`~/.zprofile` と `~/.zshrc` のどちらに書くのがよいか、Code タブのシェルがそれを読むかは **未確認** です。
- Intel の Mac での Node.js・Python の公式 `.pkg` の正確なファイル名、`/usr/local/bin/brew` が Intel の Homebrew の標準の場所であること、Intel の Mac の実機での動作は **未確認** です。

---

*この指示書は、合宿前の準備（ステップ2）用です。パスワードや PIN は、チャット・SNS・メールに貼らないでください。*
