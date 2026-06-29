# WebHook
役職設定や試合結果のアウトロが送られるようになります<br>
Discord等でわいわいがやがやするときに是非お使いください<br>
<img width="1328" height="auto" alt="image" src="https://github.com/user-attachments/assets/e5cda75b-62a7-4835-a453-6cedf9b10f19" />
## 設定方法
※ Discordサーバーの権限があることが前提です。<br>
### ① フォーラムチャンネルを用意する
フォーラムチャンネルの作成方法は省略します。<br>
### ② WebHookを作成する
<img width="528" height="auto" alt="image" src="https://github.com/user-attachments/assets/79d774be-b770-412f-ae39-e132fd07d7d6" /><br>
`チャンネルの編集`(歯車のマーク)を押します。<br>
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2e4ea7ff-8e00-4457-826d-14cb435b9581" /><br>
連携サービス ▶ ウェブフックを作成を押します。<br>

成功したら以下のような画面になります。<br>
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/f3696255-3daa-40de-bed9-56f6dce22da2" /><br>
名前はお好みで変更してください。<br>

次に`ウェブフックURLをコピー`を押してください<br>
Discord側での作業は以上になります。
### ③ AmongUs側で準備する
MODが導入されているフォルダを開き、`TOHP_DATA/options.txt`を開きます。<br>
<img width="847" height="auto" alt="image" src="https://github.com/user-attachments/assets/187c2335-6429-4147-bb02-017c1449f695" /><br>

開くとこんな感じです。<br>
<img width="566" height="auto" alt="image" src="https://github.com/user-attachments/assets/f580a030-dc53-41e1-a7f9-2a679b2cdd7b" /><br>

ファイル内の`WebHookUrl: none`の`none`の部分をURLに置換えます。<br>
<img width="652" height="auto" alt="image" src="https://github.com/user-attachments/assets/536a968d-7993-4bec-b7f1-eda6804dc9e3" /><br>
これでファイル内の操作は終了です。
### ④ ゲーム内で設定を有効にする
AmongUsを開き、歯車からTOH-P オプション ▶ ウェブフックを有効(緑色)にします。<br>
<img width="916" height="auto" alt="image" src="https://github.com/user-attachments/assets/2b4fad41-c10a-46af-bb94-5983f94c12e3" /><br>

これでウェブフックが有効になりました。
