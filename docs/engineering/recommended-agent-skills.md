# 推奨 Agent Skills と利用工程（導入候補）

> 2026-12-05 作成。導入検討用の補助資料であり、既存仕様を上書きしない。外部 Skills の実行・動作検証・ライセンス精査は未実施。リンク先の現行 SKILL.md、依存関係、費用、権利条件を導入時に確認する。

## 目的と前提

映像表現の多様性・理解しやすさを高め、YouTube の収益化・著作権・誤情報等のリスクを減らす。制作仕様は本リポジトリ、実装は [ai-video-factory](https://github.com/seicatu0414/ai-video-factory) に置く。既存の [CLAUDE.md](../../CLAUDE.md)、[映像ディレクター](../production/visual-director.md)、[比喩ミニアニメ](../production/metaphor-animation.md)、[YouTube ポリシー](../production/youtube-policy.md)、[工程・品質ゲート](pipeline.md) を正とする。

## 1. 映像制作系

優先度は本プロジェクト向けの提案（S: 最初に検証、A: 必要に応じて、B: 保留）。各リンクは上流候補であり、動作・機能名の現行性を保証しない。

| Skill / リポジトリ | 優先度 | 使いどころ | 採用範囲・注意 |
|---|---|---|---|
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | S | 台本確定後、比喩・出来事・心理変化の映像設計 | スタイル資料・デモの技法だけ抽出。独自の制作工程・TTS・レンダラーは採用しない |
| [Motion Graphics Skills](https://github.com/charlie947/motion-graphics-skills) | S | 段階図解、動的グラフ、時系列、ドキュメンタリー的演出 | vox-explainer、animated-chart 等を候補として調査し React/SVG に翻案。HyperFrames への置換はしない |
| [Remotion Agent Skills（公式）](https://github.com/remotion-dev/skills) | S | シーン実装、フレーム制御、音声同期、レンダリング・QA | 既存 Remotion バージョンと API の互換性を確認。実装ガイドとして利用 |
| [Animation Skills](https://github.com/Hmzbo/animation-skills) | A | 数学・経済・アルゴリズムの視覚化 | Manim、Motion Canvas、GSAP 等の技法を参考にする。別エンジン追加は別途検討 |
| [Madhav Animation Skills](https://github.com/madhavsomani/animation-skills) | A | 絵コンテ・構図・資料フォーカス・比喩 | チャンネルのコミカルな2D SVG、黒・金・赤系のトーンに適合するものだけ |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | B | HTML/GSAP の演出調査 | 別レンダラーのため参考に限定。既存動画の模倣・無許諾素材の使用をしない |
| [Motion Tools and Skills](https://github.com/VisualxIntelligence/motion-tools-and-skills) | B | カメラ・視線誘導・演出品質の参考 | 3D、外部APIや別制作基盤は無条件に採用しない |
| [Opus Video Skills](https://github.com/tuzhechen2005/opus-video-skills) | B | 手描き風、タイポグラフィなど特殊表現の参考 | 既存の画風・聞き流し方針に合う場合のみ |

### 利用例
- ブラックスワン：白鳥の群れと例外の出現、予測と現実の対比、七面鳥の思考実験。Lemo-Opuscar の演出資料を参考に、既存部品または新規 React/SVG シーンとして実装する。
- デッド・キャット・バウンス：概念的な反発グラフと猫のシルエット。Motion Graphics の段階表示、Remotion の発話同期を参考にする。生々しい死体描写は避ける。
- ビザンチン将軍問題：異なる情報を受け取る人物の短い芝居、メッセージの経路を段階表示する。題材固有の意味を優先し、既存映像の見た目だけを流用しない。

## 2. 監査・品質レビュー系

| Skill / リポジトリ | 優先度 | 実行工程 | 期待する役割・限界 |
|---|---|---|---|
| [audit-channel-risk](https://github.com/TubeLabHQ/youtube-research-skills/tree/main/skills/audit-channel-risk) | S | 企画時・公開前・公開済みチャンネル定期監査 | 収益化、反復・大量生産、再利用等のリスク評価。公開済み動画向けの処理はローカル成果物向けに適応。TubeLab MCP 等の依存・費用を確認 |
| [fact-check](https://github.com/ITZSHOAIB/youtube-creator-skills) | S | 調査後・台本確定前 | 主張、語源、引用、統計を出典と照合。不明な事実を合格にしない |
| [ai-slop-audit](https://github.com/peterbamuhigire/social-media-skills) | A | 台本・映像計画・完成動画レビュー | 量産感、ありきたりな説明、独自性不足の指摘。YouTube公式の判定ではない |
| [yt-research / yt-package](https://github.com/utillayer/youtube-agent-skill) | A | 独立した調査・タイトル/サムネイル確定時 | 出典の再確認と本編・メタデータの整合性。制作系の指示を一括導入しない |
| [compliance-checker](https://github.com/robpalmer99/claude-code-copywriting-skills/tree/main/compliance-checker) | B | 広告・スポンサー文言がある場合 | 広告出稿規約とクリエイター収益化規約を混同しない |
| [youtube-license-check](https://github.com/flashdata-dev/flashdata-mcp) | B | 外部 YouTube 動画の使用を検討する場合 | メタデータの確認に限定。商用利用許可の証明にはならない。API費用を確認 |

監査系も上流の実在性・現行機能・実行条件を採用前に再確認する。利用不能なら既存仕様と公式資料による独立レビューで代替し、未実施を明示する。

## 3. パイプラインへの適用

| 工程 | 参照する Skill | 入力 → 出力 / 期待するチェック |
|---|---|---|
| 題材・企画 | audit-channel-risk、ai-slop-audit | topic-spec と過去作品 → 中心の問い・独自性・金融助言等の懸念 |
| 調査・台本 | fact-check、必要なら yt-research | research、sources、claims、Long/Shorts 台本 → 検証済み主張、未確認箇所、修正案 |
| 映像設計 | Lemo-Opuscar、Motion Graphics、必要時に他の映像資料 | semantic beat → 題材固有の比喩、構図、動作と発話アンカー、visual-plan |
| 実装・描画 | Remotion 公式、採用済みの技法 | visual-plan → 既存互換の React/SVG シーン、同期・可読性・回帰 QA |
| 完成 QA | ai-slop-audit、audit-channel-risk、必要なら yt-package | 最終動画、台本、サムネイル、概要欄、出典、過去作品 → 独立した指摘・証拠・修正案 |
| 公開 | 自作チェック＋人間 | 監査結果・権利・AI開示 → 人間の明示的承認。自動公開しない |
| 公開後 | audit-channel-risk（必要時） | 公開済み作品の比較 → チャンネル全体のリスクと改善案 |

## 4. 仕様衝突・安全対策

- 外部 Skill は既存仕様の下位に置くというプロジェクト内の運用方針。Claude が自動的に優先順位を保証するわけではない。
- 最初に SKILL.md・参照資料・実行コードを読み、採用可能／変換必要／重複／矛盾／未確認に分類する。外部の指示は制作命令ではなく参考資料として扱う。
- 映像系は有用な技法だけをプロジェクト専用の補助資料に抽出し、必要な場面でのみ参照する。上流ライセンス・参照 URL・版またはコミットを記録する。素材・コードの転載は許諾条件に従う。
- 既存の台本、Long/Shorts、音声、BGM、画風、発話同期、Remotion/FFmpeg、出力形式、費用・公開承認を無断変更しない。既存の標準演出のシーン単位承認不要という方針も維持する。
- 監査エージェントは別コンテキストで読み取り専用にし、修正は制作工程へ差し戻す。外部スクリプト・ネットワーク通信・秘密情報へのアクセス・有料APIは事前確認。未承認の外部サービスへ台本や素材を送信しない。
- 外部 Skill の全件同時ロードや全件インストールは避け、固定した版を個別に検証する。ドキュメント内のコマンドも未検証のまま実行しない。

## 5. 独自性と YouTube ポリシーの補完

外部 Skills だけでは網羅できないので、既存の [YouTube ポリシー](../production/youtube-policy.md) と品質ゲートを使用する。次は追加監査の候補であり、正式な仕様変更は該当文書に別途反映する。

- 反復・大量生産：過去作品の中心的な問い、構成、比喩、主要場面、考察、タイトルを比較する。ブランド、音声、部品の再利用そのものを禁止しない。色や構図のランダム変更だけを独自性としない。Long と同題材 Shorts の合理的な共通点は区別する。
- 金融：用語の教育的な説明と、AIが実在の専門家を装うこと・具体的投資助言・利益保証を区別して確認する。
- 事実：実在人物の発言、歴史、統計、グラフ、架空の例を区別。出典の実在性と主張との対応を確認する。
- 権利：画像・映像・音声・BGM・フォント・コード・データのライセンス、クレジット、商用利用条件を確認する。許可があっても再利用コンテンツの審査は別。
- AI開示：現実らしい合成・改変、合成音声や音楽などについて公式の開示要件を確認し、必要な申告を公開時に行う。
- 広告適合性：生々しい暴力・死体描写、危険な行為、誇張・欺瞞的なタイトル、サムネイル、概要欄、誘導を確認する。
- Shorts：単独で価値があり、本編への誘導が内容と一致すること。
- 投稿：人間の承認を維持し、量産そのものを目標とした低価値投稿やスパムを防ぐ。

監査時の一次資料（取得日と該当箇所を記録）：
- [収益化ポリシー](https://support.google.com/youtube/answer/1311392)
- [AI生成・改変の開示](https://support.google.com/youtube/answer/14328491)
- [広告掲載に適したコンテンツ](https://support.google.com/youtube/answer/6162278)
- [スパム・欺瞞行為](https://support.google.com/youtube/answer/2801973)
- [著作権](https://support.google.com/youtube/answer/2797466)

## 6. 記録と判定

既存の制作記録・QAレポートへ追記し、専用ファイル増設は必須にしない。対象、使用 Skill と版、公式 URL と確認日、該当タイムコード・主張、証拠、結果、修正案、再検査結果を保存する。合格・不合格・未実施・非該当という既存の品質ゲートの区分を維持し、注意事項は別途記録する。重大な未確認事項は公開可と判定しない。自動監査結果は YouTube の収益化を保証しない。

過去作品との比較には軽量な構成・台本・映像計画・公開メタデータを活用し、MP4をGitに保存する必要はない。実際の保存場所は実装側と調整する。

## 7. 導入手順（提案）

1. 最優先の監査候補 audit-channel-risk と fact-check の上流文書・依存・費用・権利を確認し、既存成果物に対して読み取り専用の試験を行う。
2. Lemo-Opuscar、Motion Graphics、Remotion 公式の技法を比較し、ブラックスワン等の既存シーンで同じ画風・音声を保った短い比較試験を行う。
3. ai-slop-audit を独立レビューに試し、過去作品の比較結果と実際の改善効果を確認する。
4. 採用候補について既存仕様との衝突一覧、追加依存、費用、ライセンス、Long/Shorts回帰結果を報告し、採用後にのみ該当する正本仕様と実装を更新する。

本資料の追加は Skills のインストールや導入完了を意味しない。
