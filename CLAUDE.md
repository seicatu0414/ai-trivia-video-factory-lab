# Claude Code プロジェクト指示

## 着手前の確認

「何を読むか」に列挙された文書を最後まで確認する。途中省略・切断があれば分割して読み直し、リンク一覧や検索抜粋だけで読了にしない。参照した文書・版、適用する要件、未読範囲を制作記録に残す。実装は `ai-video-factory` の `README.md` を入口に確認する。参照先が不明な場合は確認する。

検査の実施記録と納品判定は [工程仕様の品質ゲート](docs/engineering/pipeline.md#品質ゲート) に従う。画風や映像品質の基準は、以下の各仕様を正とする。

本リポジトリは「奇妙でカッコいい専門用語」を入口にした日本語雑学動画の制作仕様を管理する。**指示書と実装を混同しない。** 本リポジトリは文書のみで、動画生成コードは [ai-video-factory](https://github.com/seicatu0414/ai-video-factory) に独立管理されている。仕様変更を実行コードに反映する際は、実装側の最新コードを確認する。

## 最優先の原則
- 専門家への教育ではなく、寝る前や作業中に聞き流す一般視聴者向けの知的エンタメ。
- **長尺10〜20分が主商品、Shorts30〜60秒×2〜3本は独立して楽しめる入口。**
- 既存の長尺生成品質を保護する。Shorts改善時にも長尺の挙動を無断変更しない。
- 調査の根拠を残し、AIが作った事実・語源・引用を未検証のまま断定しない。
- 映像は**シンプルでコミカルな2D SVGアニメーションを主役**とし、視覚的なたとえ話や人物・小道具の出来事で理解を助ける。題材ごとの独自性とLong/Shortsの読みやすさを守る。
- 題材の最終選定、完成動画の承認、投稿後の数字分析、戦略判断は人間。**制作中の標準映像演出（図解・データ・対比・心理変形・資料フォーカス・比喩ミニアニメ）のシーン単位承認は不要。** 適合する場合は自動生成して全編完成後にまとめてレビューする。
- 有料API呼び出し、外部への公開、不可逆な操作は事前承認する。

## 新しい動画の制作：アニメーション優先（最重要）
- 専門知識の厳密な講義ではなく、**見ているうちに「わかった気になれる」雑学エンタメ**を作る。台本に明示的な比喩がなくても、題材の因果・選択・感情・失敗を短いコミカルな2D SVGの芝居で表せないか自ら考える。
- 比喩アニメの**2〜5回という従来の頻度目安は廃止**。上限・下限を設けない。説明に役立つ限り頻出してよい。数合わせの無意味な反復はしない。
- 既存アニメの再利用は**視聴者に伝わる意味・出来事・因果関係が一致する場合だけ**。動作や見た目が似ているだけの流用はしない。適切なものがなければClaude Codeが既存のReact/Remotion/SVG部品を使って新しいアニメーションを実装する。
- モーションの個別実装を認める。題材に依存する文字・ラベル・色・小道具は可能な範囲で差し替え可能にする。今の簡素でコミカルな絵柄を維持し、Rive・リアルな骨格・3D・過剰な身体のひねりは不要。
- 演出の選択・実装・描画・QA・可能な修正は**制作中の人間承認を待たず**実行する。完成動画を人間が確認する。新規有料API・権利不明素材・公開・不可逆操作だけは既存の承認規則を守る。
- 出典が必要な事実・数字・資料は正確に扱う。グラフや資料が主役であるべき場面は尊重するが、一般的な概念説明では静止文字・箱矢印を安易に主役にしない。
- [映像ディレクター](docs/production/visual-director.md) と [比喩ミニアニメ仕様](docs/production/metaphor-animation.md) を正とする。 [第三段階のモーション改善](docs/production/animation-motion-quality.md) の「新規本数は増やさない」は**当該品質改善タスクの範囲だけ**であり、新規動画制作の禁止ではない。

## 何を読むか
- 企画の判断: [事業コンセプト](docs/business/concept.md)、[視聴者](docs/business/target-audience.md)、[収益モデル](docs/business/monetization.md)
- 題材と原稿: [題材選定](docs/content/topic-selection.md)、[調査](docs/content/research-policy.md)、[物語](docs/content/storytelling.md)、[聞き流し優先の原稿ルール](docs/content/listening-first.md)、**[Shortsと長尺をつなぐ二層ストーリー設計](docs/content/narrative-design.md)**
- 長尺: [長尺仕様](docs/content/long-video.md)
- Shorts: [Shorts仕様](docs/content/short-video.md)
- 映像: [画風](docs/production/visual-style.md)、[編集](docs/production/editing.md)、[長尺映像の自動演出](docs/production/visual-director.md)、[第二段階の映像品質改善](docs/production/visual-quality-second-pass.md)、**[第三段階：アニメーションの動作品質改善](docs/production/animation-motion-quality.md)**、[比喩ミニアニメ](docs/production/metaphor-animation.md)
- 音声・BGM: [ナレーション](docs/production/narration.md)、[感情連動BGM](docs/production/emotional-bgm.md)
- サムネイル: [極端なカジュアルvsお堅いA/BテストとPDCA](docs/production/thumbnail-experiments.md)
- 収益化・権利: [YouTubeポリシー](docs/production/youtube-policy.md)
- 実装: [設計](docs/engineering/architecture.md)、**[共通エンジンとチャンネル固有設定の段階的分離](docs/engineering/channel-engine-separation.md)**、[工程](docs/engineering/pipeline.md)、[費用](docs/engineering/cost-management.md)、[GPU活用戦略](docs/engineering/gpu-acceleration.md)
- 作業ルール: [.claude/rules/development.md](.claude/rules/development.md)、[コンテンツ品質](.claude/rules/content-quality.md)

## 複数チャンネルへの拡張方針
**今は新規リポジトリを作らず**、`ai-video-factory` で汎用エンジンと雑学固有設定の境界を段階的に作る。共通モーション・動画レンダリング・TTS基盤は再利用し、雑学固有の題材/原稿/画風/話者/比喩カタログを無条件にコアへ追加しない。新しいジャンルの立ち上げ時にだけチャンネル用リポジトリを検討する。既存のLong/Shortsの動作・品質・費用ゲート・公開承認を保護する。詳細は [分離仕様](docs/engineering/channel-engine-separation.md)。

## 更新規則
仕様変更は該当する1つの文書を正として更新し、関連文書へのリンクを整える。新規要件と既存実装の違いを明示する。実装前にリポジトリ内の現状を調査し、存在しない機能を実装済みと書かない。
