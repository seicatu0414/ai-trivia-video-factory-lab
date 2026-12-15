---
name: lab-z-image-turbo
description: Z-Image Turbo で SVG 人物に合わせた絵本背景の静止画を作るときに使う。
---

# Z-Image Turbo で SVG 人物に合わせた絵本背景の静止画を作るときに使う。

1. 素材ライブラリを検索し、適合する採用済み背景がなければ [ComfyUI](../lab-comfyui/SKILL.md) を適用。既存の動作済み構成を優先。なければ[公式テンプレート](https://github.com/Comfy-Org/workflow_templates/blob/23dd4fc5555b51eaf5adf73e70e5110b7d7dfa62/templates/image_z_image_turbo.json)を使い、Turbo本体、Qwen 3 4B、対応VAEを照合して不足分を導入する。
2. 場所、時間帯、紙層、影、色数、前景用の余白を指定。例「紙を三層に切り抜いた夕方の商店街。淡い紫の屋根、浅い影。中央下は広い無地の歩道、奥に小さな店が並ぶ。看板は無地」。文字と主役は合成側で扱う。
3. テンプレートの初期値から少数で試す。実際に接続された条件入力を確認し、無効な負の指示に頼らない。構図を直すときはseedを維持し一要素ずつ変える。横・縦の代表画面に実際のSVGと字幕を重ね、人物の視認性と動線を確認。採用原画と設定を保存し、動きが必要なら [H3](../lab-minimax-h3/SKILL.md) へ渡す。
