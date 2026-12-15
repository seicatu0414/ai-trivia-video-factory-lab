---
name: lab-ffmpeg
description: FFmpeg と ffprobe でマスターを検査し、依頼時に Discord 用軽量版を作る。
---

# FFmpeg と ffprobe でマスターを検査し、依頼時に Discord 用軽量版を作る。

1. [導入手順](../../../docs/lab/skills.md#setup)に従い両実行ファイルと必要なエンコーダを確認。以下の INPUT は実ファイルに置き換える。終了コードと映像・音声両ストリームを確認する。

```sh
ffprobe -v error -show_streams -show_format -of json "INPUT"
ffmpeg -nostdin -v error -xerror -i "INPUT" -map 0:v:0 -map 0:a:0 -f null -
```

2. 共有版を求められた場合だけ[容量計算と出力条件](../../../docs/lab/video-production.md#discord共有用の軽量版)に従う。正の映像ビットレートを確保できたら別名で -n を使ってH.264/AACへ変換。上限が厳しい場合は固有のログパスで2パス処理する。
3. 出力にも上記検査を行い、実バイト数・尺・画角・フレームレートを照合。冒頭と末尾の音ずれ、字幕、速い動きを再生確認する。超過時は予算を再計算。自動投稿しない。
