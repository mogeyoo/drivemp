# go-programming
Wifiが繋がらないときに押して気ストレスを発散するためのボタン。バイナリのダウンロードは[こちら](https://github.com/uehara1414/go-programming/releases/tag/v1-beta)から
## 概要
某大学のWifiがクソであることから生まれた、ストレスを目的としたボタンアプリです。  
現在の接続状況をWifiのssidとコメントとともに [Kuso Wifi Hub](https://kuso-wifi.ga) へ送信します。

![go-programming](https://github.com/uehara1414/go-programming/blob/master/demo/go-programming.gif?raw=true)

## 開発

### Requirements
#### Node.js
Node.js v7.0.0

#### electron-prebuilt
```
npm install -g electron-prebuilt
```

#### Install
```
git clone git@github.com:uehara1414/go-programming.git
cd go-programming
npm install
```

#### デバッグ
```
electron .
```

## リリース
### Requirements
開発時の必要物に加えて、`electron-packager`が必要です
```
npm install -g electron-packager
```

### ビルド
```
# Windows
electron-packager . go-programming --platform=win32 --electron-version=1.4.5 --icon=./poowifi.ico
# OSX
electron-packager . go-programming --platform=darwin --electron-version=1.4.5 --icon=./poowifi.icns
# Linux
electron-packager . go-programming --platform=linux --electron-version=1.4.5 --icon=./poowifi.png
```

## プルリクエスト
こんなクソアプリですし、クソリプ送るような感覚でどしどし送ってください（マージするとは言っていない）。

## 質問
[issues](https://github.com/uehara1414/go-programming/issues)にどうぞ。


## ライセンス
[MIT](https://github.com/uehara1414/go-programming/blob/master/LICENSE)
