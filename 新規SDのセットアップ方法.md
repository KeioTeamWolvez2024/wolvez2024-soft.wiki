以下では，新しいSDカードにRaspberryPi OSをダウンロードするところから作成済みのコードが使用可能になるまでの設定方法について共有する.

# SDカードにOSをダウンロード
* 自身のPCに[Raspberry Pi Imager](https://www.raspberrypi.com/software/)をダウンロード 　
* 以下のようにトップに出てくるOSを選択  
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/0b972f15-300e-48c9-be91-06ad6dfd8ecc)  
* **ストレージを選ぶ**の部分でPCに接続したSDカードを選択する  
  ![image](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/92432328-38a4-4ef8-8db4-e00f2a875b48)  

# Raspberry Pi上での初期設定
* 言語設定やキーボード設定・画面設定などはお好みで  
* ユーザーネーム：**wolvez2023**  
* パスワード：**wolvez2023**  

# cansat設定
ここでは，初期設定のインストール・OS準備完了後に行うcansat用緒設定について述べる 　
## GitHubからrepositoryをclone
方法については[公開鍵の登録](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#4-repository%E3%81%AB%E5%85%AC%E9%96%8B%E9%8D%B5%E3%82%92%E7%99%BB%E9%8C%B2)，[repositoryをclone](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#5-repository%E3%82%92%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%ABclone)を参照 　
## `requirments.sh`の実行
```
└── wolvez2023-soft
    ├── bullseye_setup
    │   ├── ap
    │   │   ├── ap_off.sh
    │   │   ├── ap_on.sh
    │   │   └── setup_ap.sh
    │   └── requirements.sh
    .
    .
    .
```
* 上記階層のbullseye_setupのディレクトリに移動し，以下コマンドを実行  
  →　このファイルは，必要なライブラリのインストールやラズパイのconfigration変更などを全て実行してくれる  
  ```
  sudo bash requirments.sh
  ```
## 設定画面での設定
* ラズパイの設定を開き，インターフェース設定において下記で**オン**としているところは必ずオンにする  
  <img width="746" alt="image" src="https://github.com/KeioTeamWolvez2023/wolvez2023-soft/assets/92346511/856becb7-ff79-4066-9033-6001d511e1d8">

## `raspi-config`での設定
[GPS使用のための設定](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GPS%E4%BD%BF%E7%94%A8%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AEOS%E8%A8%AD%E5%AE%9A)に従って設定を行う

***

以上でwolvez2023で使用するコードが回るようになります．