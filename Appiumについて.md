#### Appiumとは
https://www.htmlhifive.com/conts/web/view/library/appium

Seleniumから派生した、モバイル向けのUIテスト自動化フレームワーク
- OSS（Apache License 2.0)
- iOS/Androidに対応
- ネイティブアプリ/Webアプリ/ハイブリッドアプリに対応
- 元アプリのソースに手を加えないでテストを実行できる
- テストスクリプトはSelenium APIに準拠していて、さまざまな言語のバインディングがある。

#### 何がいいの？
Rubyでテストコード書ける(Rspecも使える)

#### デモ
```
bundle exec rspec
```
- ツイートしかけて、中断
- 検索
- 通知を表示

#### 構成
https://qiita.com/k5n/items/899cf40a0021a6a92efd

AppiumはSeleniumが元になっている

- Selemiumの構成
  - アプリケーションをテストするためのツール
- Appiumの構成
  - Selenium WebDriver の一種

#### テストコードの作成
- InspectorでIDを調べる
  https://qiita.com/tabbyz/items/d3bdebd3930860d0b473
  - Appium.app（GUI）
  - デモ
    - Android
    - iOS
- REPLあるよ
  - デモ
     ```
     bundle exec arc
     ```
  - appium console
    - https://github.com/appium/ruby_console
    - appium.txtにcapsを書く

#### 苦労した点、課題
- テストコード書くのに時間かかる
  - ID調べる
  - 試す
  - 直す
  - 調べる
  - 不安定なテストになったり

---
#### 他との比較
https://qiita.com/yosan/items/3e2782376accf57f98b3

- Appium
  - メリット
    - テスト用に特別にビルドする必要がなく、リリース相当のものでテストできる。
    - GUIツールが使いやすい。Inspectorで操作したいパーツを確認しながら、テストコードを生成できる。
  - デメリット
    - テストシナリオの作成・編集・解読にプログラミングスキルが必要。
- Carabash
  - メリット
    - テストシナリオの可読性。Gherkinはプログラマでなくても読みやすい。その気になれば日本語でも書ける。そのまま検査仕様書できるかも？
    - Gherkinの解釈結果はカスタマイズできるため、AndroidとiOSでそれぞれの解釈結果を用意することで、両OSで共通のテストシナリオを使用できる。
  - デメリット
    - テストシナリオを作成するのが難しい。このボタンはどうやったら指定できるか？等の確認にはCalabashが用意するCLIを使用する必要あり。
    - iOSではCalabash用に特別ビルドを行う必要がある。通常のTargetとCalabash用Targetの同期を取らないといけない。TargetとSchemeが自動生成されるのでWorkspaceが汚れる。
