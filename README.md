# Flutter Proxy Setup + SSL Pinning Bypass

Flutter製アプリのプロキシ設定とSSL PinningをBypassするためのFridaスクリプト\
BurpSuiteの設定を`config.js`に記述することで、Flutterアプリの通信をBurpSuite経由で行うことができます。
BurpSuiteのSupport invisible proxingにチェックをいれてください。

```
frida -U AppName \
-l ./config.js \
-l ./disable-flutter-tls-verification.js \
-l ./ios/ios-connect-hook.js \
-l ./native-tls-hook.js \
-l ./native-connect-hook.js \
-l ./ios/ios-disable-detection.js
```

こちらのスクリプトを使用させていただいてます

* https://github.com/NVISOsecurity/disable-flutter-tls-verification
* https://github.com/httptoolkit/frida-interception-and-unpinning
