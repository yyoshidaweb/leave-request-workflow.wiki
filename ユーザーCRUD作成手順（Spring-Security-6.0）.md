> [!CAUTION]
> 
> この記事は工事中です。参考にしないでください。


管理者のみが新規登録可能で、登録画面でラジオボタンにより権限を選択できる仕様です。
DBに保存したユーザーでログインできる構成になっています。


## 1. 依存関係を追加する

`build.gradle` の `dependencies` に以下の依存関係の中で含まれていないものがあれば追加してください。

```gradle
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.thymeleaf.extras.thymeleaf-extras-springsecurity6'
	compileOnly 'org.projectlombok:lombok'
	developmentOnly 'org.springframework.boot:spring-boot-devtools'
	runtimeOnly 'com.h2database:h2'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'org.springframework.security:spring-security-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

## 参考リンク

* [Spring Security 6\.0 入門](https://zenn.dev/kktworks/books/spring_security_6_sample_book)