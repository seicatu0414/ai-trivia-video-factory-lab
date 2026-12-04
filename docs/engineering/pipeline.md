# 動画生成パイプライン

## 期待される動作
人間が用語を選ぶ→**明示指定を優先し、指定がなければ金融→プログラミング・IT→マーケティングの順で実在する意味を自動選択**（判別不能なときだけ人間確認）→AIが選択された意味で調査→出典検証→題材に合う企画・Long/Shorts台本→TTS→素材取得／図解／画像生成→編集→動画・サムネイル・メタデータ出力→人間レビュー。

## 意味の特定を品質ゲートにする
- ユーザーの明示指定が最優先。それ以外は金融・投資 → プログラミング・IT → マーケティングの優先順位で、**実際に使われる意味**から最上位を採用する。
- `topic-spec.json` に確定した意味、選定根拠、選定方法（明示指定／自動選択／人間確認）、関連してよい背景、扱わない別義を保存する。
- 判定に失敗した場合だけ `MeaningReview` で停止する。意味が自動選択済みなら本調査・台本・動画生成を継続できる。
- 調査・長尺・Shorts・画像の各プロンプトにこの情報を引き渡す。
- 中間成果物について「別の意味を主題にしていないか」を検査する。逸脱はエラーとして人間レビューに戻す。
- 分野優先順位を無視した恣意的な意味選択を行わず、上位分野に無い意味を創作しない。人間の明示指定は優先する。

## 成果物の案
```text
output/<topic-slug>/
  topic-spec.json
  research.md
  sources.json
  claims.json
  long-script.md
  shorts/short-01.md
  shorts/short-02.md
  audio/
  images/
  thumbnail.png
  thumbnail-casual.png
  thumbnail-formal.png
  thumbnail-comparison.png
  thumbnail-experiment.json
  metadata.json
  long.mp4
  short-01.mp4
  short-02.mp4
  source-notes.md
  description-sources.md
  visual-plan.json
  music-plan.json
  music-licenses.json
  cost-report.json
```

同じ用語の異なる意味を別々に制作できるよう、永続的な識別子は `term` だけでなく `domain` または概念IDを含める。例：`black-swan-finance` と `black-swan-film`。

## 状態の案
Candidate → MeaningResolving →（自動判定失敗時のみ MeaningReview）→ MeaningResolved → Researching → ScriptReady → AudioReady → AssetsReady → Rendering → Review → Approved → Published。失敗時はFailedとして原因と再試行地点を保存。

## PC別のGPU処理
ローカルでGPU/エンコーダー/VOICEVOX対応とVRAM・ドライバーを検出し、同一の30〜60秒シーンでCPUとGPUの工程別時間を実測する。**品質を保ち総時間が改善する場合に限り**GPU処理を優先し、非対応環境ではCPUへフォールバックする。各PC固有の並列数・GPU設定を共有作品データから分離する。ベンチマーク結果と適用設定は `benchmark-report.json` 等に記録する。詳細は [GPU活用戦略](gpu-acceleration.md)。

## 実行性
用語ごとのCLI起動、dry-run、中断後の再開、シーン単位の画像／音声再生成、入力変更に応じた必要工程だけの再実行。

## 品質ゲート
調査で証拠のない主張を発見したら台本へ無条件に進めない。映像と音声が一致するか、権利と字幕を確認する。公開は人間の明示的承認後のみ。

### 検査の実施記録と納品判定

- 各分野の品質基準を本節へ重複転記せず、該当仕様に従って検査する。制作記録や既存のQAレポートに、参照仕様・適用箇所・検査方法・対象シーン/時刻・結果・証拠をまとめる。専用の報告ファイルを増やすことは必須にしない。
- 結果は「合格・不合格・未実施・非該当」を区別する。未実施は理由と未確認範囲、非該当は適用しない理由を記す。自動QA、目視、試聴、独立レビュー、人間の承認を混同しない。
- 実行ログや確認画像を最終成果物と対応づける。検査コードの存在だけで実施済みにせず、抜き取り確認を全編確認と報告しない。試聴できない場合も未実施と明示する。
- 不具合発見時は同じ部品・ラベル・色指定を使う箇所やLong/Shortsの派生を確認し、該当箇所を修正して最終出力で再検証する。
- 読めない文字、意図しない見切れ、重要情報を隠す重なりなどの欠陥が残る成果物は完成扱いにしない。実施できる修正・再検証は工程内で進める。検証不能な事項が残る場合は「レビュー用」として未確認範囲を明示する。


## 制作方法と受け渡し
C の制作は [実験方式](../lab/experiment.md) と [Skills](../lab/skills.md) に従う。旧演出選択、固定構成、BGM の章単位指示は廃止。既存の出力形式・同期・キャッシュ・部分再生成の契約は実装側で確認し、必要なアダプタで互換を保つ。Shorts は独立した価値を持ち、確定概念を変えない。

サムネイルA/Bは運営者指定の事業実験として [専用仕様](../production/thumbnail-experiments.md) を維持する。共通エンジンとチャンネルの境界は [分離仕様](channel-engine-separation.md) を参照し、実装先は Lab のみとする。
