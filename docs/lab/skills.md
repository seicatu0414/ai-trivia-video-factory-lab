# Skills カタログと利用方針

## ローカル制作で使うプロジェクト Skills

この仕様Labの `.claude/skills/` に同梱する。仕様LabでClaude Codeを起動し、担当工程で該当する手順を読む。実装Labから作業する場合は確認済みの仕様Labの実パスから同じファイルを直接読む。実装Labやユーザー全体への重複コピーは不要。

| 工程 | 適用する Skill | 確認する結果 |
|---|---|---|
| ローカル画像・動画生成の共通準備 | [lab-comfyui](../../.claude/skills/lab-comfyui/SKILL.md) | 実行先、必要ノード、出力の読込 |
| 不足する背景原画 | [lab-z-image-turbo](../../.claude/skills/lab-z-image-turbo/SKILL.md) | SVGと字幕を重ねた横・縦の構図 |
| 背景の画像→動画 | [lab-minimax-h3](../../.claude/skills/lab-minimax-h3/SKILL.md) | ローカルI2V試作、採否と理由 |
| ナレーション | [lab-voicevox](../../.claude/skills/lab-voicevox/SKILL.md) | 青山龍星／ノーマルの読みと実測尺 |
| 完成品検査・依頼時の軽量版 | [lab-ffmpeg](../../.claude/skills/lab-ffmpeg/SKILL.md) | 音声・映像、全尺デコード、容量 |

<a id="setup"></a>

## 不足時のインストールと復旧

制作を担当するClaude Codeが実施する。必要なものが未導入なら、その場でインストールして動作確認まで進める。候補一覧の一括導入はしない。

1. **切り分け**　現在の作業先、Skillの実体と版、実行パス、稼働プロセス、ノード、モデル検索先、権利、空き容量と費用枠を調べる。パス違い・停止中なら参照先や起動を直す。破損・非互換なら正常な版を別領域で試し、既存の正常環境を保つ。
2. **Skill**　同梱分の欠落は仕様Labの対象コミットから欠けたディレクトリだけを復元し、未コミット編集は保護する。自動認識されなければSKILL.mdを直接読む。外部Skillは下記「導入と実行」に従い、選んだ上流の実在パスを固定コミットで検査し、必要な参照ファイルと一緒にLab限定の `.claude/skills/<name>/` へ導入する。既存の同名Skillは出所と差分を照合する。
3. **実行環境**　必要な無料のローカル依存も不足分を導入する。[ComfyUI](https://www.comfy.org/download) は既存Desktopの環境を優先し、ノードは対応する環境に限定する。モデルは専用Skillの公式テンプレートから配布元・版・保存先を確認し、ハッシュとサイズを照合。[VOICEVOX](https://voicevox.hiroshiba.jp/) は対象話者を含む環境、[FFmpeg](https://ffmpeg.org/download.html) はffprobe同梱の対応ビルドを選ぶ。既存環境の一括更新や共有ファイルの上書きは避ける。
4. **再試験**　必要なら実行中ジョブが終わってから該当サービスだけを再起動。専用Skillの最小入力で実出力を開き、成功後に本制作へ戻る。案件の RESUME.md に使用したSkill・入手元・版・導入先・試験結果・残課題を残す。モデル等の大容量ファイルをGitに入れない。
5. **解決できない場合**　有料API、未許可の外部送信、権利未確認、不可逆な変更は既存の制約に従う。自動でクラウド版に切り替えない。該当処理の失敗理由と再開条件を残し、許可済みの代替や独立工程を進める。未試験のものは成功扱いにしない。

## 外部 Skills の候補

以下は会話で挙がった導入候補。上流の実在性、現行の Skill 名、内容、対応エージェント、ライセンス、依存・費用は導入前に再検証する。外部Skillは必要工程で選定して導入する。S は先行検証、A は追加候補、B は必要時のみ。評価は仮説であり実測結果ではない。

## 企画・台本
| 候補 | 優先 | 使いどころ |
|---|---|---|
| [Creator Skills](https://github.com/novincode/creator-skills) | S | story-craft、hook-craft、human-writing 候補：独自の切り口、構成、自然な語り |
| [Storytelling Skills](https://github.com/yaxeen/storytelling-skills) | S | 好奇心、対立、意外性、長尺の物語設計 |
| [Claude Creator Skills](https://github.com/AskAboutAI/claude-creator-skills) | S | 複数の物語構造、冒頭フックの参考 |
| [Script Structure](https://github.com/TheCraigHewitt/skills) | A | 構成レビュー、テンポ、興味を失う区間 |
| [CC Skill Write Script](https://github.com/bohdan-aif/cc-skill-write-script) | A | 冒頭・中盤の興味維持、伏線、台本の推敲 |
| [Video Editing Skills](https://github.com/iuliacodau/video-editing-skills) | A | 人物の行動・障害・変化を中心にした物語 |
| [Script Claude Skill](https://github.com/chets18/script-claude-skill) | A | 適法な参考資料の構成分析。台本・表現のコピーは禁止 |

最初に企画・構成能力を検証する。固定のストーリー型を順番に使い回したり、フックの誇張や視聴維持のための引き延ばしを強制したりしない。日本語の聞き流し品質は別途評価する。

## 映像制作
| 候補 | 優先 | 使いどころ |
|---|---|---|
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | S | 比喩・出来事・心理変化、表現技法 |
| [Motion Graphics Skills](https://github.com/charlie947/motion-graphics-skills) | S | 図解、グラフ、時系列、演出 |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) | S | 既存 React/Remotion での実装、同期、描画 |
| [Animation Skills](https://github.com/Hmzbo/animation-skills) | A | 数学、経済、アルゴリズムの視覚化 |
| [Madhav Animation Skills](https://github.com/madhavsomani/animation-skills) | A | 絵コンテ、構図、資料フォーカス |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | B | HTML/GSAP の演出参考。別エンジン導入は別実験 |
| [Motion Tools and Skills](https://github.com/VisualxIntelligence/motion-tools-and-skills) | B | カメラ・視線誘導 |
| [Opus Video Skills](https://github.com/tuzhechen2005/opus-video-skills) | B | 特殊表現・タイポグラフィ |

## 調査・監査
| 候補 | 優先 | 使いどころ |
|---|---|---|
| [fact-check](https://github.com/ITZSHOAIB/youtube-creator-skills) | S | 台本前後の主張・出典照合 |
| [audit-channel-risk](https://github.com/TubeLabHQ/youtube-research-skills) | S | 公開前・公開済み作品の規約リスク。MCP依存とローカル対応を確認 |
| [ai-slop-audit](https://github.com/peterbamuhigire/social-media-skills) | A | 台本・完成品の量産感と独自性 |
| [yt-research / yt-package](https://github.com/utillayer/youtube-agent-skill) | A | 独立調査・タイトルと本編の整合性 |
| [compliance-checker](https://github.com/robpalmer99/claude-code-copywriting-skills) | B | 広告・スポンサー表現。収益化規約とは別 |
| [youtube-license-check](https://github.com/flashdata-dev/flashdata-mcp) | B | 外部動画のライセンス情報。許諾の証明ではない |

## 導入と実行
1. 上流 SKILL.md と参照資料・実行コードを読み、適用工程、入力・出力、権限、費用、ライセンス、対応環境を確認。候補名の存在が確認できない場合は未確認と記録。
2. 版・コミットを固定し、採用／翻案／重複／矛盾／保留に分類。不要なスクリプト、外部送信、秘密情報アクセスは許可しない。
3. 企画者、構成作家、台本編集、映像ディレクター、実装、独立監査の責務ごとに必要な Skill のみ選択する。役割のために必ず別エージェントを増やす必要はない。
4. C では成果要件・制約に反しない制作方法を Skill に委譲する。旧 HOW と矛盾するだけなら採用可能。制作工程全体を上流に置換せず、既存エンジン互換を守る。
5. 監査は別コンテキストで読み取り専用。問題と修正案を返し、制作側が修正・再検査する。
6. 使用した版、参照範囲、採用理由、出力、失敗、トークン消費を記録。利用不能時は代替方法と未検証範囲を明記する。

全候補を同時インストールしない。Skill の指示は権限を付与しない。外部コードやデモは権利条件を確認し、必要なノウハウを抽出・翻案する。既存の旧候補資料は参考として残す。

## 初回の低コスト運用
企画・台本は Creator Skills、映像は Lemo-Opuscar、必要な図解は Motion Graphics、実装は Remotion公式、監査は fact-check / ai-slop-audit / audit-channel-risk を先行候補とする。上流確認・版固定が済んだもののみ必要工程で参照。全候補をインストール・全文ロードしない。同一工程の重複生成を避ける。機械検査を優先し、AIは意味・面白さ・独自性等を確認する。一組制作後に問題部分だけ改善する。その他の候補は必要性が判明した時のみ追加する。

## 商品要件の優先
映像Skillsは、比喩・出来事アニメを採用するか否かではなく、どのように豊かに表現するかを担当する。カード・文字中心のテンプレートを安易に選ばない。既存演出が意味に合わなければ新規実装する。Skillsが未導入でも商品品質を省略しない。
