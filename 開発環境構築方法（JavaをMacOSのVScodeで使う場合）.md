# 1. JDK17（Amazon Corretto 17）をインストール
本プロジェクトでは実務を想定し、無料で商用利用可能なOpen JDKのひとつであるAmazon Corretto 17を利用します。
1. [ダウンロードページ](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html)から環境に合った`.pkg`形式のファイルをダウンロードする
    * 使用PCがIntel Mac なら `x64` 用、Apple Silicon(M1/M2 など)なら`aarch64`用のファイルを選ぶ
2. ダウンロードしたファイルを開いて、ウィザードの手順に従いインストールする
3. インストール後、ターミナルで以下のコマンドを実行し、正しくインストールされたことを確認する
```bash
java -version
```
`openjdk version "17.0.x" ...`と表示されればインストールできています。

4. ターミナルで以下のコマンドを実行し、JAVA_HOME変数をAmazon Corretto 17バージョンのJDKに設定する（既存の設定は上書きされます。）
```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc   # インストール済みの JDK 17 を自動で参照する JAVA_HOME を ~/.zshrc に追記
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc                 # JAVA_HOME/bin を PATH に追加して、ターミナルで java や javac が使えるようにする
source ~/.zshrc                                                        # ~/.zshrc の変更を即座に反映させる（新しいターミナルを開いたときと同じ状態にする）
```

* 参考リンク
    * [Amazon Corretto 17 のインストール手順 \(macOS 11 以降\) \- Amazon Corretto 17](https://docs.aws.amazon.com/ja_jp/corretto/latest/corretto-17-ug/macos-install.html)
    * [Mac環境でのJava開発！環境変数・PATHの通し方を学ぼう！ \| ポテパンスタイル](https://style.potepan.com/articles/18810.html)

# 2. Extension Pack for Javaをインストール
1. VScodeの拡張機能Extension Pack for Javaをインストール
    * 公式ドキュメント：[Extension Pack for Java \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
2. VScodeを再起動する
3. 拡張機能の動作確認
    * 適当なフォルダに`Hello.java`というファイルを作成し、以下のコードをコピーペーストする
```
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

4. VScode右上の▶️ボタンをクリックし、Javaアプリケーションを実行する

<img width="152" height="32" alt="スクリーンショット 2025-10-04 11 20 44" src="https://github.com/user-attachments/assets/cf699b54-00d9-44ba-8c25-6ac0a7d442f4" />

VScode上のターミナルに`Hello World`と表示されればOK

5. 動作確認ができたら作成したフォルダは不要なので削除して構いません。

* 参考リンク
    * [Javaをvscodeで使う\(macOS\) \#VSCode \- Qiita](https://qiita.com/kobari_h/items/4b39f4a9772cc4ee2b0a)

# 3. Spring Boot Extension Packをインストール
1. VScodeの拡張機能Spring Boot Extension Packをインストールする
    * 公式ドキュメント：[Spring Boot Extension Pack \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-boot-dev-pack)
2. VScodeを再起動
3. Spring Bootの動作確認をする
    * [Spring Boot プロジェクトの作成 \- Spring Initializr](https://spring.pleiades.io/quickstart)を参考に、Spring Bootプロジェクトを作成する
    * チュートリアルではEclipseが使用されているが、VScodeの場合は以下の手順で開始する
        * `Ctrl + Shift + P` を押してコマンドパレットを開く
        * 「Spring Initializr」と入力して、Gradle プロジェクトの生成を開始する
        * バージョン等の選択肢はチュートリアルを参考にしながら、ウィザードに従って設定を進める

ブラウザ上で、`Hello World!`が表示されればOK

4. 動作確認ができたら作成したフォルダは不要なので削除して構いません。

# 4. 本リポジトリをgit cloneする
VScodeで任意のフォルダを開き、ターミナルで以下のコマンドを実行してこのリポジトリをgit cloneする
```
git clone https://github.com/yyoshidaweb/Leave-request-workflow.git
```
* 参考リンク
    * [リポジトリをクローンする \- GitHub Docs](https://docs.github.com/ja/repositories/creating-and-managing-repositories/cloning-a-repository)

## アプリ起動方法
ターミナルで以下のコマンドを実行する。
```bash
./gradlew bootRun 
```

# 5. VScodeで自動整形をオンにする（任意）
以下の記事を参考に、自動整形をオンにします。
* [VSCode の Java 開発環境にフォーマッターを設定する \#Formatter \- Qiita](https://qiita.com/ryo8000/items/60714fa9c5ce261c1798#%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%E5%80%A4%E3%82%92%E5%A4%89%E6%9B%B4)

## 手順（簡易版）
VScodeの設定を開き、設定内の検索窓に以下の各設定項目名（`java.format.settings.url`など）を入力し、それぞれ設定していきます。
1. `java.format.settings.url`に以下のフォーマッターファイルを指定
    * https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml
1. `java.format.settings.profile`に以下のプロファイル名を指定
    * `GoogleStyle`
1. `editor.formatOnPaste`のチェックをオンにする
1. `editor.formatOnSave`のチェックをオンにする
1. `editor.formatOnType`のチェックをオンにする
1. VScodeのJavaファイルを開いた状態で右クリックし、`ドキュメントのフォーマット`をクリック
    * デフォルトフォーマッタが設定されていない旨の警告が出た場合は、警告に従ってJava用のデフォルトフォーマッタを設定する

---

# 補足

## 依存関係を後から追加したい場合
1. [Spring Initializr](https://start.spring.io/)を開き、`Add dependencies`ボタンから追加したい依存関係をクリック
2. `Explore`ボタンからbuild.gradleを開き、`dependencies {}`内の必要そうな行をコピーして、ローカルの`build.gradle`ファイルに追記する

記載例：`spring-boot-starter-thymeleaf`を追加する場合
```
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf' //この行を追加
}
```