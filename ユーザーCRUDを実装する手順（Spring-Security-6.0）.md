> [!CAUTION]
> この記事は工事中です。参考にしないでください。

# この記事のゴール

ユーザーのCRUD（新規登録、一覧表示、編集、削除）の機能を実装する。



---



# R. 一覧表示機能の実装

まずは、`/users`のパスでユーザー一覧を表示する機能を実装します。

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
.requestMatchers("/users/**").hasRole("ADMIN")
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
