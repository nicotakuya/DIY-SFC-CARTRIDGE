# DIY SFC CARTRIDGE
## 概要
SFC用のフラッシュROMカートリッジ基板の自作。
<img width="954" height="409" alt="Image" src="https://github.com/user-attachments/assets/cedea6fb-3dfc-4956-9566-e98fc81921a8" />

・4MbitフラッシュROMを2つ載せると8Mbitになります。

・PICマイコンには「SuperCIC」を書き込みます。

## ファイル説明
・SFC_FLASH.COMP : カートリッジ基板のプリント基板データ。CADLUS X用。

・SFC_WR.COMP : フラッシュROMライターのプリント基板データ。CADLUS X用。

・wr_sfc.py : フラッシュROM書き込みプログラム。Raspberry Pi+Python用。

・sfc.prg : フラッシュROM書き込みプログラム。Raspberry Pi+Pi STARTER用。

## 部品リスト
カートリッジ基板
・(U1/U2)4Mbit フラッシュメモリ SST39SF040-70-4C-PHE

・(U3)74HC139

4Mbitが1個の場合はJP1=ONにして、ROM信号をCHIP0に直結しますので、74HC139が不要です。

・(U4)PICマイコン PIC12F629-I/P

・(PSW1)リセッタブルヒューズ

・(C1)100 micro F 電解コンデンサ

ライター
・(U1/U2)16bit I/Oエキスパンダ MCP23S17。

・(U3)48M05 5V低ドロップ三端子レギュレータ。

・(CN1)カードエッジコネクタ 2.5mmピッチのSFC仕様を推奨します。

・(D1/D2)小信号ダイオード。

・(R1/R2/R3)1.5k ohm 抵抗。

・(LED1/LED2/LED3)LED。

・(PSW1)リセッタブルヒューズ。

・(C1)100 micro F 電解コンデンサ
