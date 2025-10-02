# Macの場合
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

## 参考リンク
* [Amazon Corretto 17 のインストール手順 \(macOS 11 以降\) \- Amazon Corretto 17](https://docs.aws.amazon.com/ja_jp/corretto/latest/corretto-17-ug/macos-install.html)

# Windowsの場合
## 参考リンク
* [Amazon Corretto 17 のインストール手順（Windows 10 以降） \- Amazon Corretto 17](https://docs.aws.amazon.com/ja_jp/corretto/latest/corretto-17-ug/windows-install.html)