# 組み立て参考用写真集

ボードを組み立てる際の参考となる写真を設置しています。

## 全体写真
<img width="auto" alt="1778544307862" src="https://github.com/user-attachments/assets/9181a96c-47a0-48e2-97e0-3be59d038d93" />

## 接続チャンネル番号想定
<img width="auto" alt="board" src="https://github.com/user-attachments/assets/f7e97abf-37fc-4755-8dfe-520117ce6f75" />


## ADS1115 モジュール
VDDとA3の方向に注意し、親基板に合わせて設置。接続部をグルーガンで止めるとなお良い

<img width="auto" alt="1778544307826" src="https://github.com/user-attachments/assets/c57d4bac-94bd-4b9c-bfd4-c5458345b992" />

## HX711 モジュール
DOUT/SCK信号用ダンピング抵抗(R1~R15)は 10～100Ω程度を推奨、抵抗なしでジャンパしてもOK  
秋月HX711モジュールとのコネクタ接続部は最も不安定なので、グルーガンでの固定を**強く推奨**

<img width="280" height="auto" alt="1778544307694" src="https://github.com/user-attachments/assets/f159a8f9-c49e-4e5b-bfff-9d8278a7c283" />
<img width="280" height="auto" alt="1778544307713" src="https://github.com/user-attachments/assets/3cbfd29c-cabe-4113-bb77-dc2ababc057f" />
<img width="280" height="auto" alt="1778544307733" src="https://github.com/user-attachments/assets/2f6128b2-7cbe-4e94-a89b-60f17f022813" />

## GP8403 モジュール
基板とM3ネジで固定し付属のケーブルで基板と接続、接続部をグルーガンで止めるとなお良い。  
"+-CD"のケーブル方向に注意。間違えるとモジュールが壊れます。  
左から順に、I2Cのアドレスを0x58(↓↓↓/000),0x59(↓↓↑/001),0x5A(↓↑↓/010),0x5B(↓↑↑/011)に設定する。  

<img width="280" height="auto" alt="1778545355830" src="https://github.com/user-attachments/assets/851db676-1c3d-42e2-a793-e08d9b761ebf" />
<img width="280" height="auto" alt="1778545355848" src="https://github.com/user-attachments/assets/32f1dba9-ad1a-4684-86ac-0e0b27ee0d2c" />
<img width="280" height="auto" alt="1778545083867" src="https://github.com/user-attachments/assets/b457e31a-3a6e-4e10-a347-bbfcbbd48aa0" />
<img width="400" height="auto" alt="1778545923612" src="https://github.com/user-attachments/assets/83aaa6de-a87b-4c86-ba2f-53f3ec5a43ec" />
<img width="400" height="auto" alt="1778545923596" src="https://github.com/user-attachments/assets/2f91a22b-281a-418b-b4df-12cee58b345f" />

## Arduino Nano R4 周辺
外部電源(DC IN)を使用しない場合は、J25,D1は不要。  
通電確認用のLEDも不要の場合、R70,D8も不要。  
[LEDが眩しければ計算の後、抵抗R70を交換して](https://akizukidenshi.com/catalog/pages/led-r-calc.aspx)電流を調整    
コンデンサC1/C42をみだりに大きい容量のものを使用すると、USBデバイスとして認識しなくなります。  

<img width="auto" alt="1778545923632" src="https://github.com/user-attachments/assets/9e977b46-ebe0-46a2-a8fb-015fe51a71b2" />

## 極性のあるパーツ
コンデンサ(C1/C2/C42)とLED(D8)とダイオード(D1)には極性があります。要注意。  
LEDについては心配なら両極性LEDというのも売っています。参考まで。  

<img width="280" height="auto" alt="1778546203599" src="https://github.com/user-attachments/assets/422be4ec-1359-4a1f-ac8e-7ca8a4ca7d72" />
<img width="280" height="auto" alt="1778546203555" src="https://github.com/user-attachments/assets/2a2b1ce1-da7d-4150-b977-38a00c4c7775" />
<img width="280" height="auto" alt="1778546203584" src="https://github.com/user-attachments/assets/cfc3d552-8104-4b60-80af-578bcc301b0f" />

# 最低限の購入物のBOM
| 仕入先 | 品番 / ID | 個数 |
|--------|-----------|-----:|
| 秋月電子 | [[100167](https://akizukidenshi.com/catalog/g/g100167/)](https://akizukidenshi.com/catalog/g/g100167/) | 4 |
| 秋月電子 | [[103216](https://akizukidenshi.com/catalog/g/g103216/)](https://akizukidenshi.com/catalog/g/g103216/) | 16 |
| 秋月電子 | [[103786](https://akizukidenshi.com/catalog/g/g103786/)](https://akizukidenshi.com/catalog/g/g103786/) | 2 |
| 秋月電子 | [[106568](https://akizukidenshi.com/catalog/g/g106568/)](https://akizukidenshi.com/catalog/g/g106568/) | 1 |
| 秋月電子 | [[109862](https://akizukidenshi.com/catalog/g/g109862/)](https://akizukidenshi.com/catalog/g/g109862/) | 8 |
| 秋月電子 | [[110102](https://akizukidenshi.com/catalog/g/g110102/)](https://akizukidenshi.com/catalog/g/g110102/) | 2 |
| 秋月電子 | [[110272](https://akizukidenshi.com/catalog/g/g110272/)](https://akizukidenshi.com/catalog/g/g110272/) | 1 |
| 秋月電子 | [[111577](https://akizukidenshi.com/catalog/g/g111577/)](https://akizukidenshi.com/catalog/g/g111577/) | 1 |
| 秋月電子 | [[112986](https://akizukidenshi.com/catalog/g/g112986/)](https://akizukidenshi.com/catalog/g/g112986/) | 2 |
| 秋月電子 | [[114217](https://akizukidenshi.com/catalog/g/g114217/)](https://akizukidenshi.com/catalog/g/g114217/) or [[114611](https://akizukidenshi.com/catalog/g/g114611/)](https://akizukidenshi.com/catalog/g/g114611/) | 8 |
| 秋月電子 | [[114247](https://akizukidenshi.com/catalog/g/g114247/)](https://akizukidenshi.com/catalog/g/g114247/) | 2 |
| 秋月電子 | [[116967](https://akizukidenshi.com/catalog/g/g116967/)](https://akizukidenshi.com/catalog/g/g116967/) | 1 |
| 秋月電子 | [[117439](https://akizukidenshi.com/catalog/g/g117439/)](https://akizukidenshi.com/catalog/g/g117439/) | 1 |
| 秋月電子 | [[117897](https://akizukidenshi.com/catalog/g/g117897/)](https://akizukidenshi.com/catalog/g/g117897/) | 2 |
| 秋月電子 | [[144217](https://akizukidenshi.com/catalog/g/g144217/)](https://akizukidenshi.com/catalog/g/g144217/) | 1 |
| 秋月電子 | [[414217](https://akizukidenshi.com/catalog/g/g414217/)](https://akizukidenshi.com/catalog/g/g414217/) | 1 |
| 秋月電子 | [[131211](https://akizukidenshi.com/catalog/g/g131211/)](https://akizukidenshi.com/catalog/g/g131211/) | 1 |
| 秋月電子 | [[112370](https://akizukidenshi.com/catalog/g/g112370/)](https://akizukidenshi.com/catalog/g/g112370/) | 8 |
| Amazon/Aliexpressなど | ADS1115 | 2 |
| DFRobot | DFR0971 GP8403モジュール (https://www.digikey.jp/ja/products/detail/dfrobot/DFR0971/18069239) | 4 |
| **合計** | | **75** |