# VNC接続方法
## VNC接続用アプリケーション（Mac/Windows）
ダウンロードページリンク：[https://www.realvnc.com/en/connect/download/viewer/](https://www.realvnc.com/en/connect/download/viewer/)
## ラズパイ側VNC設定
* ラズパイの設定画面でVNC接続を可能にする
➡︎していないと接続できない.  
* 写真.  
  ![image](https://user-images.githubusercontent.com/92346511/231075903-fc269500-b88f-44ca-8bf9-c6f36ef92dd8.png)
## ラズパイのAP化
**AP化設定の別wiki参照**：  
[**[旧OS]-cansat（ラズパイ）のAP化**](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/%5B%E6%96%B0OS%5D-cansat%EF%BC%88%E3%83%A9%E3%82%BA%E3%83%91%E3%82%A4%EF%BC%89%E3%81%AEAP%E5%8C%96)  
[**[新OS]-cansat（ラズパイ）のAP化**](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/%5B%E6%96%B0OS%5D-cansat%EF%BC%88%E3%83%A9%E3%82%BA%E3%83%91%E3%82%A4%EF%BC%89%E3%81%AEAP%E5%8C%96)
## PCから接続
* VNCveiwerの検索欄で接続先ipを入力.  
  * AP化した後のラズパイのipアドレスはAP化が完了した際に表示されるので要確認（AP化をONにするためのbashファイルにも記載.）  
* `username`と`password`を入力.  
  * 2023年度 　
    * `username`：**wolvez2023**  
    * `password`(同bashファイルに記載)：**wolvez2023**
  * 2022年度 　
    * `username`：**pi**  
    * `password`(同bashファイルに記載)：**wolvez2022**
* 次回以降パスワード記憶に✅
  