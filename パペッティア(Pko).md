# パペッティア
陣営：インポスター<br>
判定：`キルできる`がオンの場合：ファントム　オフの場合：インポスター<br>

![image](https://github.com/user-attachments/assets/f6dc9171-fc34-4f8e-a80c-c32916ca0eca)

## 参考/移植元
[TownOfHost様](https://github.com/tukasa0001/TownOfHost)より<br>

## 役職概要
キルした対象に、対象が次に近づいたクルーをキルさせることができる<br>
対象がキルした相手がキル発動するものであった場合、対象にその効果が反映される。<br>
`キルできる`がオンの場合、ワンクリックボタンを使用してモードを切り替えることができる<br>
モードには「キルモード」と「パペット作成モード」があり、パペット作成モードでキルボタンを押すとキルはキャンセルされ、パペット作成が発動する<br>
キルモードでキルした場合は通常キルになる<br>

## 能力
△ パペット作成 (キル時自動発動)<br>
　 キルした対象をパペットにします<br>

## 設定
|設定名|(設定値 / デフォルト値)|説明|
|-----|----------------------|----|
|キルクール(秒)|0/180/0.5 (25)||
|パペット有効化までの時間(秒)|0/100/0.5 (5)|||
|★キルできる|on/off (off)|||

★・・・Pkoで追加
## 補足説明/仕様
・パペットは<a href="https://github.com/KYMario/TownOfHost-K/wiki/君臨者">君臨者</a>、仲間のインポスターをキルすることが出来ません。<br>
・パペット作成対象が<a href="https://github.com/KYMario/TownOfHost-K/wiki/ベイト">ベイト</a>,<a href="https://github.com/KYMario/TownOfHost-K/wiki/インセンダー">インセンダー</a>でも効果は発揮されません<br>
・パペットがが<a href="https://github.com/KYMario/TownOfHost-K/wiki/ベイト">ベイト</a>,<a href="https://github.com/KYMario/TownOfHost-K/wiki/インセンダー">インセンダー</a>をキルすると効果が発揮されます<br>
・パペット作成後、`パペット有効化までの時間`が経過するまではキルが行われません