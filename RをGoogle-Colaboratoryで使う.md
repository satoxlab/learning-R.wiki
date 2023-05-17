###　はじめに
Rでのコーディングの基礎を初めに簡単に概説しておきます。詳細については各自で勉強すること、この教材では実践しながら習得することを想定しています。
Rの基礎についてはRクックブックのレシピを参照するのがオススメです。初学者には手元にあると良い一冊です（第一版はPDFが公開されています）。

個々人でコンピューターのOS・バージョン・仕様が異なることを考慮し、この教材では[Google Colaboratory](https://colab.research.google.com/)でのRの演習とします。
Google ColaboratoryでRを使用するためには複数の方法がありますが、簡単にRを使い始める方法はプログラミング言語を指定しつつ、新しいノートブックを作ることです。以下のリンクがそれに該当します：
[https://colab.research.google.com/notebook#create=true&language=r](https://colab.research.google.com/notebook#create=true&language=r)

ただし、この方法だとGoogle Driveとの連携ができなくなります。
そこで、Google Colaboratoryへのファイルのアップロード・ダウンロードを初めに解説しておきます。

### 1. ファイルのアップロード
**1.1 ブラウザからの方法**

解析に必要なファイルをブラウザで指定してアップロードするには、Google Colaboratoryを開いたウインドウの左側にフォルダアイコンをまずクリックします。
![google_colaboratory_upload_files_0](https://github.com/satoxlab/learning-R/assets/66337673/caa4fa64-ac66-4d16-972c-53d0ca42d779)

次にファイルアップロード用のアイコンをクリックすると、ファイルを選択するウインドウが開きますのでアップロードするファイルを選択してください。
![google_colaboratory_upload_files_1](https://github.com/satoxlab/learning-R/assets/66337673/e2690df8-3c28-4a45-aa3d-d6cfd1e17b5a)

**1.2 クラウド等からのファイル取得**

Google ColaboratoryはLinux OSで動いていますので、bash等が使えます。RからOS情報を取得するためには`Sys.info()`を実行すると表示されます。
```
Sys.info()

sysname'Linux'release'5.15.107+'version'#1 SMP Sat Apr 29 09:15:28 UTC 2023'nodename'd339c7006c4f'machine'x86_64'login'unknown'user'root'effective_user'root'
```





