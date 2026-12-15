スマイルスイッチ PWA版

【GitHub Pagesへの配置】
1. このZIPを解凍します。
2. 中にある index.html、占いスマイル.css、manifest.webmanifest、service-worker.js、icons フォルダを、GitHubリポジトリの公開フォルダ直下へアップロードします。
3. index.html が公開URLで開けることを確認します。
4. AndroidのChromeでそのURLを開き、右上の「︙」→「アプリをインストール」または「ホーム画面に追加」を選びます。

【重要】
・PWAはHTTPSで公開する必要があります。GitHub PagesはHTTPSに対応しています。
・既存HTMLが参照している images/ と videos/ の素材フォルダは、このZIPには含めていません。元の素材フォルダも同じ階層にアップロードしてください。
・Instagram画像、Google Fontsなど外部配信の素材は、オフラインでは表示されない場合があります。
・公開先がリポジトリのサブフォルダでも動くよう、PWAの参照先は相対パスにしています。
