# Skills-first 実験

## 仮説
細かい制作方法（HOW）を強制するより、成果要件（WHAT）と制約を維持し、専門 Skills に方法を委ねて品質ゲートで検査する方が、面白さ・独自性・映像の多様性を高められるか検証する。自動化率を維持し、人間のシーン単位承認を増やさない。

## 固定ベースライン
仕様 Lab の複製時点: 1b4be19f39d939b09a2769fe347ac4fa3ce44029。実装 Lab の複製時点: 69f94b072e94997b2a06687bc57e496ac96eab2e。旧ルールの全文は固定コミットの Git 履歴に保存。現行の旧制作文書は短い案内と必要な成果条件に置換。実際の実験開始時には取得可能性と checkout を再確認する。本番は変更しない。Lab エンジン側の旧指示・本番へのリンク・出力先・自動公開等を調査し、Lab 専用に変更するまで制作実験を開始しない。

## 比較群
| 群 | 制作方法 | 目的 |
|---|---|---|
| A | 複製時点の旧仕様のみ | 現行方式の基準 |
| B | 旧仕様＋検証済み Skills | Skills 追加のみの効果 |
| C | Lab 成果要件・制約＋同じ検証済み Skills＋品質ゲート | HOW 緩和の効果 |

A/B は旧仕様 checkout を読み取り専用で参照し、旧 CLAUDE.md の本番への書き込み先指定は Lab 安全境界に置換する。C の制作コンテキストに旧制作ルールを常時読み込ませない。比較群に共通の安全・権利・費用・最終承認条件、題材、調査資料、モデル、可能な限り音声・実装基盤を揃える。変更した変数を記録する。別セッション、別出力ディレクトリ、必要なら別 worktree を使用し、他群の生成物・新規部品・キャッシュが混入しないようにする。

## 段階
0. Lab の参照先分離、実行環境・既存テスト・比較素材の確認。
1. 旧指示の責務を分類し、成果要件と制約を確認。
2. 企画・台本系 Skills を個別検証。ブラックスワン、デッド・キャット・バウンス、ビザンチン将軍問題で A/B/C の台本比較。
3. 映像系 Skills を追加し、同一台本・同一音声の短いシーンで映像効果を切り分ける。
4. 監査系 Skills を読み取り専用で試し、意図的に欠陥を含む非公開テスト資料で検出漏れ・誤検知を確認。
5. Long/Shorts の完成セットを A/B/C で比較し、費用・時間・品質を記録。
6. 人間が採否を決定。本番反映は別 PR とし、自動同期しない。

## 制作時の流れ（C）
題材・意味確定 → 調査 → 企画候補の比較 → 台本 → 独立した事実確認 → 映像設計 → 実装・同期・レンダリング → 独立監査 → 人間レビュー。これは責務と受け渡しの定義であり、章構成や演出のテンプレートではない。必要な工程の再試行を許可する。

各企画候補は中心の問い・視聴価値・主な根拠・構成案を持つ。異なる切り口を複数検討し、過去作品との類似性、面白さ、聞き流しやすさ、資料の充実度で選定する。候補数や物語形式は固定しない。人間の企画意図が入力されれば尊重するが、追加入力を必須にしない。Long と Shorts は同一調査を共有し、Shorts 単体でも価値を持たせる。

## 旧ルールの扱い
| 旧資料 | C での責務 |
|---|---|
| business/concept, target-audience, monetization | 事業要件の由来・参考 |
| content/topic-selection, research-policy | 意味確定・出典管理の参考。必須事項は Lab 成果要件に集約 |
| content/storytelling, narrative-design, listening-first, long-video, short-video | 制作方法・尺の参考。固定章構成や数値ノルマは適用しない |
| production/visual-style, visual-director, metaphor-animation, editing | 演出技法の参考。2D SVG 優先等は強制しない |
| production/visual-quality-second-pass, animation-motion-quality | 過去の失敗・品質検査の参考 |
| production/narration, emotional-bgm, thumbnail-experiments | 音声・BGM・サムネイルの現行設定・比較条件の参考 |
| production/youtube-policy | 権利と規約の参考。最新公式資料で監査 |
| engineering/architecture, pipeline, cost-management, gpu-acceleration, channel-engine-separation | 技術互換性・予算・実行性の参考。本番パスを実行先にしない |
| engineering/recommended-agent-skills | 旧候補一覧。C の運用は skills.md を優先 |

この分類は実験用の責務変更。表の旧制作資料は現行版では削減済みであり、旧全文は固定コミットから取得する。残る技術文書や実装側のルールの全項目監査は未実施。実装上必要な契約・検査が見つかれば requirements.md / quality.md に移し、実験条件の変更を記録する。
