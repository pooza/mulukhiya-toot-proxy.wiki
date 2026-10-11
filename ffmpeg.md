## FreeBSDでの利用

他OSの場合は、適宜読み替えてください。

- "multimedia/ffmpeg" をportsからビルド推奨。バイナリパッケージは用途に適さない。
  - MP3のサポートを要追加。（`LAME` をチェック）
  - WebPのサポートの追加推奨。（`WEBP` をチェック）

## モロヘイヤでの利用

[[VideoFormatConvertHandler]]および[[AudioFormatConvertHandler]]が内部的にffmpegを実行する。

### サイレント音声トラックの付加（5.12.0〜）

音声トラックのない動画をアップロードすると、Mastodonはその動画をgifv（ループアニメーション）として扱い、再生コントロールが表示されない。この問題を回避するため、音声なし動画には1kbps AACのサイレント音声トラックを自動付加する。ファイルサイズの増加は5分の動画で約37KBと無視できるレベル。

### 変換の締切（5.37.0〜）

ffmpeg 1 回あたりの実行時間には上限がある。

```yaml
ffmpeg:
  timeout: 90 # 秒・既定
```

- [[VideoFormatConvertHandler]] の中では、ハンドラの締切（`/handler/video_format_convert/timeout`）から逆算した**残り時間と、この上限の短いほう**で ffmpeg を打ち切る。ハンドラの締切より必ず先に ffmpeg が止まるので、どの段階で時間切れになったかがログに残る。
- ハンドラの外（rake・CLI など）では、この上限だけが効く。
- ⚠ **0 以下にしないこと。**上限が無効になる（5.37.0 時点では schema で弾いていない）。
- ⚠ ハンドラの timeout を 95 秒より上に上げても、ffmpeg はこの上限（既定 90 秒）で切られる。長い動画を許すなら両方を上げる。

### 締切で子プロセスを止める（5.40.0〜）

締切が来た時点で、ffmpeg / ffprobe のプロセスを実際に止める（[#4794](https://github.com/pooza/mulukhiya-toot-proxy/issues/4794)）。
5.39.x までは、締切が来ても子プロセスの終了を待っていたため、締切を超えた変換は最後まで走り続け、締切の後に間に合った変換が失敗扱いになっていた。

- 止め方は TERM → 2 秒待つ → KILL。ffmpeg は TERM で出力を閉じて終わる
- 締切で止めるたびに、syslog に error が 1 行出る（`message: 'timed out'`）
- 同じ仕組みが `/ffmpeg/probe/timeout`（既定 30 秒）と、WebUI からの再起動の締切 `/daemon/restart/timeout/seconds`（既定 60 秒）にも効く
