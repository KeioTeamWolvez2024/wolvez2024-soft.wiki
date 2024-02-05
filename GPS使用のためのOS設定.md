# 以下参考サイト 　
  * [Raspberry piシリアル通信の有効化](https://tech-and-investment.com/raspberrypi2-5-uart-setting/)
## 手順
* ターミナルで以下コマンドを入力 　
  ```
  sudo raspi-config
  ```  
* インターフェースの設定画面に入る 　
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/3e7ee4cd-a830-49de-96b0-0ae32f0bb410)  
* シリアルポートの設定に入る 　
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/5612a27a-2780-4fb6-8a0d-990ab32abe3e)
* `Would you like login shell …`の問いに対しては「いいえ」  
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/3a5eb5c5-981e-4f7a-8770-aff48ade4189)  
* `Would you like serial port hardware …`の問いに対しては「はい」 　
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/4db98683-8338-4f42-91ed-c753bfc7f8c5)
* 以降は，了解→終了→再起動の順に選択すれば良い．