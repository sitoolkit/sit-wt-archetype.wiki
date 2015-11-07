ここではSIT-WTを使ってAndoroidのネイティブアプリ、ハイブリッドアプリをテストする手順を説明します。



## 動作環境

SIToolkitの動作環境に加え、以下のソフトウェアをインストールしてください。

+ Android SDK
+ Appium Desktop Apps



### Android SDK

#### Android SDKのインストール

以下のURLからAndroid Studio、Stand-Alone SDK Toolsのいずれかをダウンロードし、インストールします。
http://developer.android.com/intl/ja/sdk/installing/index.html



#### Android SDKパッケージのインストール

Android SDKを実行し、以下のパッケージをインストールします。
  
* テストに使用するAPIバージョン(ex. Android 5.1.1 (API 22))の一式
* Extras > Indel x86 Emulator Accelarator (HAXM Installer)



#### 仮想デバイスの作成

AVD Managerを実行し、テストに使用する仮想デバイスを作成します。作成したら起動することを確認します。



### Appium Desktop App



#### Appium Desktop Appのインストール

以下のURLから最新のをダウンロードし、インストールします。

https://bitbucket.org/appium/appium.app/downloads/

 + appium.dmg (for Mac OS X)
 + AppiumForWindows.zip (for Windows)



#### Appium Desktop Appの設定

Appium Desktop Appを起動し、ウィンドウ上部中央のAndoroidアイコンをクリックします。「**Launch Device**」＞「**Launch AVD**」セレクトボックスに、テストしたいAndroid仮想デバイスを選択します。「**Advanced**」＞「**Android SDK Path**」にAndroid SDKがインストールされているパスを指定します。



## Demo:テストの実行



#### プロジェクトの作成

ターミナルで以下のコマンドを実行し、プロジェクトの作成、および資源の展開を行います。(この手順はクイックスタートと同じです。)
```sh
mvn -DarchetypeGroupId=org.sitoolkit.wt -DarchetypeArtifactId=sit-wt-archetype -DarchetypeVersion=LATEST -DgroupId=a.b.c -DartifactId=sit-wt -Darchetype.interactive=false -B archetype:generate
cd sit-wt
mvn -P setup
```

#### Appium Desktop Appの起動

Appium Desktop Appを起動します。


#### テストの実行

ターミナルで以下のコマンドを実行します。

**ネイティブアプリの場合**
```
mvn -P ci,android-native-demo
```
**ハイブリッドアプリの場合**
```
mvn -P ci,android-hybrid-demo
```
