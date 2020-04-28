# [Flutter](https://flutter.dev/)
Flutter (フラッター) は、Googleによって開発されたフリーかつオープンソースのモバイルアプリケーションフレームワークです。FlutterはAndroidやiOS向けのアプリケーションの開発に利用されています。

## 環境構築と新規プロジェクト作成
* [ドキュメント](https://flutter.dev/docs)
* [環境設定](https://github.com/nekoharuyuki/flutter_test/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)
* [新規プロジェクト作成](https://github.com/nekoharuyuki/flutter_test/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90)

## iOS simulatorで実行する
```
$ open -a Simulator
$ flutter run
```

## FlutterやDartのパッケージ
FlutterやDartの各種パッケージは、「Dart packages」で探せます。
* [Dart packages](https://pub.dev/)

Flutterでは、外部パッケージなどの依存関係やアプリの設定は pubspec.yaml に記述します。
```
$ flutter packages get
```
pubspec.yamlに記載された外部パッケージなどが取得され、使えるようになります。