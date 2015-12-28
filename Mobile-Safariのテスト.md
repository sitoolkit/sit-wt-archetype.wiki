ここではSIT-WTを使ってiOS端末実機でMobile Safari上の自動テストを実行する手順を説明します。
全体の大まかな流れは下記の通りです。

* 動作環境
* SafariLauncherのビルド
* 固有の設定が必要なパラメータの設定
* Demo:テストの実行

## 動作環境
SIToolkitの動作環境に加え、以下のソフトウェアをインストールします。
+ Xcode
+ Homebrew
+ Node.js
+ Appium
+ ideviceinstaller
+ ios-webkit-debug-proxy
+ ios-deploy

下記コマンドでソフトウェアの入手およびインストールを行います。

```
xcode-select --install
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install node
npm install -g appium
npm install -g ios-deploy
brew install ideviceinstaller
brew install ios-webkit-debug-proxy
```
+ **xcode-select**
Xcodeインストール済みであれば実行不要です。xcode-selectコマンドを実行するとコマンドライン・デベロッパ・ツールのインストールを促すポップアップが表示されます。「Xcode を入手」ボタンを押下するとApp StoreのXcodeページが表示されるため、「インストール」ボタンを押下して、Xcodeのインストールを開始します。

+ **ruby**
上記rubyコマンドはOS X 用パッケージマネージャーであるHomebrewのインストールです。brewコマンドによるパッケージのインストールが可能になります。

+ **npm**
Node.js用パッケージマネージャであるnpmはNode.jsに同梱されているため、個別のインストールは必要ありません。


### Appiumのインストール確認
Appiumはappium-doctorコマンドでインストールの確認ができます。以下の通りコマンドを実行し、「iOS Checks were successful.」と表示されればOKです。
```
$ appium-doctor
Running iOS Checks
✔ Xcode is installed at /Applications/Xcode.app/Contents/Developer
✔ Xcode Command Line Tools are installed.
✔ DevToolsSecurity is enabled.
✔ The Authorization DB is set up properly.
✔ Node binary found at /usr/local/bin/node
✔ iOS Checks were successful.
...
```

### 実機の設定

#### UI Automation有効化
Appiumで自動テストを実行するための設定です。

「設定」＞「デベロッパ」＞「Enable UI Automation」スイッチをONにします。

#### Web Inspectorの有効化
ios-webkit-debug-proxyで実機上のWebViewにアクセスするため、Web Inspectorを有効にします。

「設定」＞「Safari」＞「詳細」＞「Webインスペクタ」スイッチをONにします。
## SafariLauncherのビルド

実機でのMobile Safariの起動にはSafariLauncherと呼ばれるiOSアプリを使用します。
以下のコマンドでSafariLauncherのビルドおよび実機への転送を行います。

```
git clone https://github.com/appium/appium.git
cd appium
./reset.sh --ios --real-safari
ios-deploy --debug --bundle ./node_modules/safari-launcher/build/Release-iphoneos/SafariLauncher.app
```

転送が成功すると実機上でSafariLauncherアプリが起動されます。画面中央にあるLaunch Safariリンクをタップすると、Mobile Safari上でアップルのサイトが開きます。
アプリの動作が確認できたらターミナル上でq ＞ Enterを入力し、アプリを終了します。


## 固有の設定が必要なパラメータの設定

[iOSアプリのテスト](https://github.com/sitoolkit/sit-wt-archetype/wiki/iOS%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88#%E5%9B%BA%E6%9C%89%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%8C%E5%BF%85%E8%A6%81%E3%81%AA%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E8%A8%AD%E5%AE%9A)と同様、sit-wt-runtime-conf.xmlにあるmobileSafariDemoプロファイルの下記項目を設定します。

* Device Name
* UDID
* Device Pixcel Ratio


## Demo:テストの実行

以下のコマンドでテストプロジェクトの作成・テスト実行を行います。
テスト対象端末はPCに接続してロックを解除し、ホーム画面を開いた状態にします。

```
mvn -DarchetypeGroupId=org.sitoolkit.wt -DarchetypeArtifactId=sit-wt-archetype -DarchetypeVersion=LATEST -DgroupId=a.b.c -DartifactId=sit-wt -Darchetype.interactive=false -B archetype:generate
cd sit-wt
mvn -P setup
osascript -e 'tell application "Terminal" to do script "appium -U <UDID> --safari --browser-name \"Safari\""'
osascript -e 'tell application "Terminal" to do script "ios_webkit_debug_proxy -c <UDID>:27753 -d"'
mvn -P ci,mobile-safari-demo
```

ログの確認をし易くするため、appiumとios_webkit_debug_proxyはそれぞれ新規ターミナル上で実行します。osascriptコマンドでAppleScriptを使用し、ターミナル起動とコマンド実行をします。「\<UDID\>」は、テスト対象端末のUDIDに置き換えて実行します。