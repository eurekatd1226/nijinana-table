# nijinana table (unofficial)

Unofficial manual web table for the Nijisanji card game Nijinana.
For the owner and friends. No official card images are included.
Card effects and win/loss are handled manually by the players.

Build: B1-4efc18458c

Online play uses WebRTC with an invite/answer code exchange.
Cloudflare STUN and TURN are enabled by default. For direct connections only, turn off TURN before exchanging codes. WebRTC chooses the available route. Players and connection services may see your IP address.

Once connected, choose a deck and finish opening hands on the playmat. The opponent's color slots appear in reverse order. The enlarged log sits below the deck on your right, mirrored for the other seat.

## オンライン版でカード画像を使う

1. 各自が「オンライン対戦」→「画像ZIPを取り込む」→「画像ZIPを選ぶ」で自分の画像ZIPを開きます。接続後も盤面上部の「画像ZIP」から操作できます。
2. 一致枚数と差し替え件数を確認し、「このブラウザに保存」を押します。手元の一式が全カードに対応していれば441枚です。PNG、JPEG、WebP に対応しています。
3. 画像は各自のブラウザのサイトデータに保存されます。対戦相手に送る画像関連情報はセット全体の版と枚数だけです。画像本体、ファイル名、個別のハッシュは送りません。版が異なる場合や画像がない場合もそのまま対戦できます。
4. 再読み込み後も同じブラウザ・プロファイルで利用できます。保存が消えた場合や不一致が出た場合は元のZIPを再度取り込んでください。両者でアプリのビルド番号をそろえてください。
