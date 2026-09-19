# ヴァンパイア(Pko)
陣営: インポスター<br>
判定: インポスター<br>

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/a2154c4b-6cdb-41b4-a1c1-950bc7c50d5b" /><br>

## 参考/移植元
[TheOtherRoles様](https://github.com/TheOtherRolesAU/TheOtherRoles)より

## 役職概要
プレイヤーを噛むことで遅延キルが可能<br>
(時間が経過 or 会議が始まると死亡する)<br>
[ベイト](https://github.com/KYMario/TownOfHost-K/wiki/ベイト)、[インセンダー](https://github.com/KYMario/TownOfHost-K/wiki/インセンダー)の場合遅延キルは発生せず通常キルになりターゲットの能力が発動される。

## 能力
△ 吸血(キル時自動発動)<br>
　 [ベイト](https://github.com/KYMario/TownOfHost-K/wiki/ベイト)、[インセンダー](https://github.com/KYMario/TownOfHost-K/wiki/インセンダー)以外にキルを行うと自動発動<br>
　 一定時間が経つ or 会議発生でターゲットがその場で死亡する

## 設定
| 設定 | 設定値&デフォルト | 説明 |
| :--- | :--- | :--- |
| **キルクール(秒)** | `0/180/0.5(30)` | |
| **殺害までの時間(秒)** | `1/1000/0.1(10)` | |
| **噛んだ相手の移動速度が低下する** | `On/Off(On)` | |
| **└ 発動するまでの残り時間** | `0/1000/1(10)` | |
| **★ 会議開始時、噛まれた人を通知する** | `On/Off(On)` | |

★・・・Pkoで追加

## 補足説明/仕様
- 吸血により死亡した場合、死因は"噛殺"
- [君臨者](https://github.com/KYMario/TownOfHost-K/wiki/君臨者)には吸血,通常キルは発生しません
- `嚙んだ相手の移動速度が低下する`がOnの場合、`発動するまでの時間`が経過後、吸血ターゲットの移動速度がだんだん遅くなります。
- [ラストインポスター](https://github.com/KYMario/TownOfHost-K/wiki/ラストインポスター)が付与されていてもキルクール減少効果は反映されません

## Kからの追加/変更点
- 会議開始時に噛まれた人を通知する設定が追加されました。