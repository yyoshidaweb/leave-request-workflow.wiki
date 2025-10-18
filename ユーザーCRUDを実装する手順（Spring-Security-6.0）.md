> [!CAUTION]
> この記事は工事中です。参考にしないでください。

# この記事のゴール

ユーザーのCRUD（新規登録、一覧表示、編集、削除）の機能を実装する。



---



# R. 一覧表示機能の実装

## この章のゴール

http://localhost:8080/users でユーザー一覧を表示する機能を実装する。

## 1. コントローラーの作成

`src/main/java/com/example/leave_request_workflow/controller/UserController.java`に以下のコードを追記

1. importを追加

```java
import com.example.leave_request_workflow.repository.UserRepository;
import org.springframework.ui.Model;

```

2. UserControllerクラス内に以下を追加

```java

    // UserRepositoryを使うためのフィールドを定義
    // finalを付けることで「コンストラクタで必ず初期化される」ことを保証する
    private final UserRepository userRepository;

    // コンストラクタインジェクション
    public UserController(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    // ユーザー一覧を表示
    @GetMapping("/users")
    public String listUsers(Model model) {
        model.addAttribute("users", userRepository.findAll());
        return "users/index";
    }

```



## 2. ユーザー一覧ページの作成

`src/main/resources/templates/users/index.html`を新規作成し、以下のコードを記述する

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>ユーザー一覧</title>
</head>

<body>
    <h1>ユーザー一覧</h1>

    <table>
        <tr>
            <th>ID</th>
            <th>名前</th>
            <th>メールアドレス</th>
            <th>権限</th>
        </tr>
        <tr th:each="user : ${users}">
            <td th:text="${user.id}"></td>
            <td th:text="${user.name}"></td>
            <td th:text="${user.email}"></td>
            <td th:text="${user.roles}"></td>
        </tr>
    </table>

    <a th:href="@{/}">
        トップに戻る
    </a>
</body>

</html>
```


## 3. SecurityConfigで認可を追加する

`src/main/java/com/example/leave_request_workflow/config/SecurityConfig.java`の`.authorizeHttpRequests()`内に以下のコードを追記する

```java
                        .requestMatchers("/users").hasRole("ADMIN")
                        .requestMatchers("/users/").hasRole("ADMIN")
                        .requestMatchers("/users/index").hasRole("ADMIN")
```



## 4. 権限がない場合に表示する403エラーページを作成する

`src/main/resources/templates/error/403.html`を新規作成し、以下のコードを記述する

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>403エラー</title>
    <link th:href="@{/css/style.css}" rel="stylesheet" type="text/css">
</head>

<body>
    <h1>403エラー：実行する権限がありません</h1>
    <ul>
        <li>status : [[${status}]]</li>
        <li>error : [[${error}]]</li>
    </ul>
    <a th:href="@{/}">トップページに戻る</a>
</body>

</html>
```



## 5. ダッシュボードにユーザー一覧へのリンクを追加する

`src/main/resources/templates/dashboard.html`に以下を追記する

```html
    <!-- 管理者にのみ表示 -->
    <a th:href="@{/users}" sec:authorize="hasRole('ADMIN')">
        ユーザー一覧
    </a>
```



## 6. 動作確認

ブラウザで http://localhost:8080/ を開き、管理者としてログインし、[ユーザー一覧](http://localhost:8080/users)リンクをクリックし、以下の情報が表示されれば成功です。

ID | 名前 | メールアドレス | 権限
-- | -- | -- | --
1 | admin | admin@example.com | ROLE_ADMIN
2 | user | user@example.com | ROLE_USER

> [!NOTE]
> `ROLE_ADMIN` や`ROLE_USER`はSpring Security上の権限名です。  
> 画面表示する場合は「管理者」など人が分かる表現に変換する必要があります。  
> 例えば、以下のように権限ごとに表示制御する方法があります。
> ```html
> <span sec:authorize="hasRole('ADMIN')">管理者</span>
> <span sec:authorize="hasRole('USER')">一般ユーザー</span>
> ```



---



# C. 新規登録機能の実装

> [!IMPORTANT]
> 本プロジェクトの開発環境ではデータの永続化をしていないため、新規登録されたユーザーはアプリ終了時に消滅します。

## この章のゴール

以下の新規ユーザー登録機能を実装する。
1. http://localhost:8080/register で新規ユーザー登録フォームを表示
2. 登録ボタン押下で新規ユーザーを保存する。その際、パスワードは暗号化されて保存される。
3. 登録完了後、ログイン画面にリダイレクトされる

> [!NOTE]
> 登録後にログイン画面にリダイレクトする仕様は、学習用・簡易実装向けの意図です。  
> 実務では登録後に自動ログインさせてダッシュボードやマイページに直接遷移する場合が多いですが、本プロジェクトでは登録処理とログイン処理を分離して理解しやすくするためにこのフローを採用しています。  
> また、自動ログインを実装する場合は`AuthenticationManager`や`SecurityContextHolder`を利用する必要があります。

## 依存関係を追加

`build.gradle`に以下が含まれていなければ追加する。
```gradle
implementation 'org.springframework.boot:spring-boot-starter-validation'
```



## UserエンティティにDB制約を追加

`src/main/java/com/example/leave_request_workflow/entity/User.java`に以下のコードを追記する

1. importを追加

```java
import lombok.NoArgsConstructor;
import jakarta.persistence.Column;
```

2. `User`クラスに以下のアノテーションを追加

```java
@NoArgsConstructor // JPAがエンティティを復元するために必要（lombokが空のコンストラクタを自動生成してくれる）
```

3. 以下のフィールドにバリデーションを追加する

```java
    // メールアドレスを一意に制限
    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String roles;
```

4. 新規作成専用のコンストラクタを追加

```java
    // 新規作成専用のコンストラクタ
    public User(String email, String password, String name) {
        this.email = email;
        this.password = password;
        this.name = name;
        this.roles = "ROLE_USER"; // 初期値は常に一般ユーザー
    }
```



## フォーム入力を受け取るためのDTOを作成

`src/main/java/com/example/leave_request_workflow/form/UserForm.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.form;

import lombok.Data;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;



// フォーム入力を受け取るためのDTO
@Data
public class UserForm {
    @NotBlank
    @Email
    private String email;

    @NotBlank
    private String password;

    @NotBlank
    private String name;
}

```



## 登録ロジック用のサービス層を作成する

`src/main/java/com/example/leave_request_workflow/config/UserService.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.config;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import com.example.leave_request_workflow.form.UserForm;
import com.example.leave_request_workflow.entity.User;
import com.example.leave_request_workflow.repository.UserRepository;

// 登録ロジック
@Service
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    public void register(UserForm form) {
        // パスワードを暗号化してから保存
        String encodedPassword = passwordEncoder.encode(form.getPassword());
        User user = new User(form.getEmail(), encodedPassword, form.getName());
        userRepository.save(user);
    }
}

```



## コントローラーの作成

`src/main/java/com/example/leave_request_workflow/controller/UserController.java`に以下のコードを追記

1. importを追加

```java
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import com.example.leave_request_workflow.config.UserService;
import com.example.leave_request_workflow.form.UserForm;
```

2. サービス層を使うためのフィールドを追加する

```java
private final UserService userService;
```

3. コンストラクタにサービス層を追加するため、以下のように修正する

```java
    public UserController(UserRepository userRepository, UserService userService) {
        this.userRepository = userRepository;
        this.userService = userService;
    }

```

4. 登録フォーム表示と登録処理の記述を追加する

```java
    // 登録フォームの表示
    @GetMapping("/register")
    public String showRegisterForm(@ModelAttribute("userForm") UserForm userForm) {
        return "register";
    }

    // 登録処理
    @PostMapping("/register")
    public String register(@ModelAttribute UserForm userForm) {
        userService.register(userForm);
        return "redirect:/login";
    }

```



## 新規ユーザー登録フォームを作成

`src/main/resources/templates/register.html`を新規作成し、以下のコードを記述する。

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>新規ユーザー登録</title>
</head>

<body>
    <h2>新規ユーザー登録</h2>

    <form th:action="@{/register}" th:object="${userForm}" method="post">
        <label>名前: <input type="text" th:field="*{name}" required></label><br>
        <label>メールアドレス: <input type="email" th:field="*{email}" required></label><br>
        <label>パスワード: <input type="password" th:field="*{password}" required></label><br>
        <button type="submit">登録</button>
    </form>

</body>

</html>

```



## SecurityConfigで`/register`のパスを認証不要に設定する。

`src/main/java/com/example/leave_request_workflow/config/SecurityConfig.java`の`.authorizeHttpRequests()`内に以下を追記する。

```java
                        .requestMatchers("/register").permitAll() // 新規ユーザー登録ページは認証不要

```



## トップページに新規ユーザー登録リンクを追加する。

`src/main/resources/templates/index.html`に以下を追記する。

```html
    <a th:href="@{/register}" sec:authorize="!isAuthenticated()">
        新規登録
    </a>
```



## ログインページに新規ユーザー登録リンクを追加する。

`src/main/resources/templates/login.html`に以下を追記する。

```html
    <a th:href="@{/register}" sec:authorize="!isAuthenticated()">
        新規登録はこちら
    </a>
```



## 動作確認

以下の手順で確認できれば成功です。
1. http://localhost:8080/register で新規ユーザー登録フォームを表示する
2. フォーム入力後、登録ボタン押下で新規ユーザーを登録する
3. 登録完了後、ログイン画面にリダイレクトされる
4. 登録したメールアドレスとパスワードでログインする
5. 登録した名前が正しく、権限が`一般ユーザー`になっていることを確認する
6. ログアウトし、`admin@example.com`としてログインする
7. ユーザー一覧ページに新規登録したユーザーの情報が表示されていることを確認する
