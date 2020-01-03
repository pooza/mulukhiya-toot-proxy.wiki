- MP3への変換が出来る様に、LAMEエンコーダを有効にする必要あり。  
  FreeBSDでは`LAME`オプションにチェックを入れ、ports "multimedia/ffmpeg" をビルド。


## FreeBSDでの利用
他OSの場合は、適宜読み替えてください。
- "multimedia/ffmpeg" をportsからビルド。バイナリパッケージは用途に適さない。
  - MP3のサポートを追加。（`LAME` をチェック）