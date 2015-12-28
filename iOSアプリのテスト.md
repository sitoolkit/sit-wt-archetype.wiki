ここではSIT-WTを使って実機上でiOSのハイブリッドアプリをテストする手順を説明します。


## 動作環境

SIToolkitの動作環境に加え、以下のソフトウェアをインストールしてください。
+ Xcode
+ Command Line Tools
+ Appium Desktop Apps
+ ideviceinstaller
+ ios-webkit-debug-proxy

### Xcode

#### Xcodeのインストール

App StoreからXcodeを入手し、インストールします。

https://itunes.apple.com/us/app/xcode/id497799835?mt=12

### Command Line Tools

#### Command Line Toolsのインストール

以下のURLから最新版をダウンロードし、インストールします。

https://developer.apple.com/downloads/


### Appium Desktop App

#### Appium Desktop Appのインストール

以下のURLから最新版をダウンロードし、インストールします。

https://bitbucket.org/appium/appium.app/downloads/

 + appium.dmg (for Mac OS X)


### ideviceinstaller

#### ideviceinstallerのインストール

以下のリンク先を参考に、インストールします。

https://github.com/libimobiledevice/ideviceinstaller

[Homebrew](http://brew.sh/index_ja.html)がインストール済みであれば、以下のコマンドでインストールが可能です。

```
brew install ideviceinstaller
```

### ios-webkit-debug-proxy

#### ios-webkit-debug-proxyのインストール

以下のURLから最新版をダウンロードし、インストールします。

https://github.com/jchuong/ios-webkit-debug-proxy

こちらも以下のコマンドでインストール可能です。

```
brew install ios-webkit-debug-proxy
```


## demoappのipaファイル作成

デモテスト用のsimple-loginアプリをiOS用にビルドし、ipaファイルを作成します。

### Node.js, Ionicのインストール(対象者のみ)

#### Node.jsのインストール

以下のURLから最新版をダウンロードし、インストールします。

https://nodejs.org/en/

#### Ionicのインストール

以下のコマンドでインストールします。

```
npm install -g cordova ionic
```

#### Ionicの動作確認

```
cd sit-wt/demoapp/simple-login
ionic serve
```
ブラウザが起動し、simple-loginのアプリが使えるようになったらインストール成功です。


### iOSビルド

```
cd sit-wt/demoapp/simple-login
ionic platform add ios
ionic build ios
```

### ipaファイル作成

ビルドしてできたプロジェクトファイルを開き、コード署名を付与します。
続けて以下のコマンドでxcarchiveを作成します。

```
cd sit-wt/demoapp/simple-login/platforms/ios
xcodebuild -target "simple-login" -scheme "simple-login" -configuration Debug clean archive -archivePath ./simple-login.xcarchive
```

作成したxcarchiveからipaファイルを作成します。

```
/usr/bin/xcrun -sdk iphoneos PackageApplication "/absolute/path/to/demoapp/simple-login/platforms/ios/simple-login.xcarchive/Products/Applications/simple-login.app" -o "/absolute/path/to/simple-login.ipa"
```
ipaファイル出力先である"/absolute/path/to/simple-login.ipa"部分のパス指定は任意です。

## 固有の設定が必要なパラメータの設定

/sit-wt/src/main/resources/sit-wt-runtime-conf.xmlを開き、iosHybridDemoプロファイルの下記項目を設定します。

* Device Name
* UDID
* app
* Device Pixcel Ratio

UDIDはテスト対象端末の端末固有識別子、appは作成したipaファイルの絶対パスを指定します。
```
      <entry key="deviceName" value="<DeviceName>" />
      <entry key="udid" value="<UDID>" />
      <entry key="app" value="/absolute/path/to/simple-login.ipa" />
```

Device Pixel Ratioは論理ピクセルを物理ピクセルに変換するための比率です。エビデンスのhtmlに出力する赤枠の縦横の長さ、座標の算出に使用します。IOSHybridElementPositionSupportクラスのコンストラクタ引数として設定します。
```
    <bean id="elementPositionSupport" class="org.sitoolkit.tester.domain.appium.IOSHybridElementPositionSupport">
      <constructor-arg type="double"><value>3.0</value></constructor-arg>
    </bean>
```

端末ごとのDevice Pixcel Ratioは以下の通りです。

|Device Name|Device Pixel Ratio|
|:----------|-----------------:|
|iPhone 6 Plus, iPhone 6s Plus|3.0|
|iPhone 4, 4s, 5, 5s, 6|2.0|
|iPhone 2G, 3G, 3GS|1.0|


## 実機の設定

### UI Automation有効化
Appiumで自動テストを実行するための設定です。

「設定」＞「デベロッパ」＞「Enable UI Automation」スイッチをONにします。

### Web Inspectorの有効化
ios-webkit-debug-proxyで実機上のWebViewにアクセスするため、Web Inspectorを有効にします。

「設定」＞「Safari」＞「詳細」＞「Webインスペクタ」スイッチをONにします。

### プロファイル有効化
実機上でアプリを使用可能にするための設定です。

「設定」＞「一般」＞<sup>※</sup>「デバイス管理」＞アカウント名＞"アカウント名を信頼"＞信頼をタップします。

※iOS 9.1までは「プロファイル」と表示されていました。

## Demo:テストの実行

### プロジェクトの作成

ターミナルで以下のコマンドを実行し、プロジェクトの作成、および資源の展開を行います。(この手順はクイックスタートと同じです。)
```sh
mvn -DarchetypeGroupId=org.sitoolkit.wt -DarchetypeArtifactId=sit-wt-archetype -DarchetypeVersion=LATEST -DgroupId=a.b.c -DartifactId=sit-wt -Darchetype.interactive=false -B archetype:generate
cd sit-wt
mvn -P setup
```

### Appium Desktop Appの起動

Appium Desktop Appを起動し、ウィンドウ上部中央のAppleアイコンの下にあるラジオボタンを選択して「Launch」ボタンをクリックします。


### ios-webkit-debug-proxyの起動

以下のコマンドでios-webkit-debug-proxyを起動します。

```
ios_webkit_debug_proxy -c <UDID>:27753 -d
```


### iOS端末の準備

テスト対象端末をPCに接続してロックを解除し、ホーム画面を開いた状態にします。

### テストの実行

ターミナルで以下のコマンドを実行します。

```
mvn -P ci,ios-hybrid-demo
```