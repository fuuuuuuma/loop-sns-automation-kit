# SNS永久機関キット — ループエンジニアリングでSNSを自動化する

YouTube「AI収益化ラボ」の解説動画
**「ループエンジニアリングでSNSを完全自動化させる」** のプレゼント資料です。

動画で紹介した「SNS永久機関」のファイル構造・プロンプト・設計シートを、
そのままコピーして使える形でまとめています。

- 解説スライド: https://fuuuuuuma.github.io/loop-sns-automation-slides/

---

## ループエンジニアリングとは

**「ゴール」と「検証方法」を設計して、AIが自分で回り続けるループを作る技術**です。

```
ゴール → 実行 → 検証 → 修正 →（ゴール達成まで自動で戻る）
```

人間が毎回プロンプトを打つのではなく、

1. 何を達成したら終わりか（ゴール）
2. できたかどうかをどう確かめるか（検証）

を先に決めて、あとは Claude Code の `/loop` に任せます。
Claude Code を作った Boris Cherny 氏も「もうプロンプトは打たない。私の仕事はループを書くことだ」と公言している、2026年の標準的な使い方です。

---

## このキットの中身

```
loop-sns-automation-kit/
├── README.md                      ← このファイル
├── CLAUDE.md                      ← AIの行動ルール（憲法）テンプレ
├── .claude/skills/                ← 媒体別の投稿スキル（部品）
│   ├── x-post/SKILL.md            ← X投稿文の作り方
│   ├── note-post/SKILL.md         ← note記事の作り方
│   └── tips-post/SKILL.md         ← Tips記事の作り方
├── memory/                        ← 文体・失敗パターンの記憶置き場
│   ├── MEMORY.md                  ← 記憶の索引
│   ├── feedback_x_post_format.md
│   └── feedback_note_article_format.md
├── prompts/
│   └── loop-prompts.md            ← そのまま使える /loop プロンプト集
└── goal-verification-sheet.md     ← 媒体別ゴール・検証・公開方式の早見表
```

---

## 導入手順（5分）

### 1. このリポジトリをダウンロード

```bash
git clone https://github.com/fuuuuuuma/loop-sns-automation-kit.git
```

（GitHubに慣れていない方は、緑の「Code」ボタン →「Download ZIP」でもOK）

### 2. 自分の作業フォルダにコピー

```bash
mkdir -p ~/SNS-Loop && cd ~/SNS-Loop
cp -r /path/to/loop-sns-automation-kit/{CLAUDE.md,.claude,memory} .
mkdir output
```

### 3. CLAUDE.md を自分用に書き換える

`CLAUDE.md` 内の `<<あなたの〇〇>>` となっている箇所（チャンネル名・文体の好みなど）を埋めてください。

### 4. Claude Code を起動してループを回す

```bash
cd ~/SNS-Loop
claude
```

起動したら `prompts/loop-prompts.md` のプロンプトをコピーして実行するだけです。

---

## 安全に運用するための3原則

このキットは「制作は全自動、公開の責任は人間」という設計です。

1. **上限を決める** — 回数・時間の上限をループに書く。無限ループは事故のもと
2. **「公開」は人間の承認制** — 生成・下書きまで自動。世に出る瞬間だけ人間が押す
3. **YouTube への自動投稿はしない** — BANリスクがあるため、生成＋保存までで止める

詳しくは `goal-verification-sheet.md` の「公開方式」列を参照してください。

---

## ライセンス・免責

- 個人・商用問わず自由に改変して使ってください（再配布時はこのリポジトリへのリンクを添えてもらえると嬉しいです）
- 各SNSの利用規約・自動化ポリシーは変わります。運用前に必ず最新の規約を確認してください
- 本キットの利用によって生じたいかなる損害についても、作者は責任を負いません
