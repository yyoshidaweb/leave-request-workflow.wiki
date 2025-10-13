# この記事のゴール
`data.sql`で初期データとして投入したユーザーでログインした後、 http://localhost:8080/dashboard にアクセスした際にログイン中のユーザー情報を画面に表示すること。

> [!WARNING]
> 
> この記事の手順を実施すると、アプリを起動する度にデータベースが初期化されるようになります。
>
> 本番環境など、データを永続化したい場合は別の方法を試してください。

---

# 1. 依存関係を追加する

`build.gradle` の `dependencies` に以下の依存関係の中で含まれていないものがあれば追加してください。

```gradle
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.thymeleaf.extras:thymeleaf-extras-springsecurity6'
	compileOnly 'org.projectlombok:lombok'
	developmentOnly 'org.springframework.boot:spring-boot-devtools'
	runtimeOnly 'com.h2database:h2'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'org.springframework.security:spring-security-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

```



# 2. application.propertiesにH2関連の記述を追加する

`src/main/resources/application.properties`に以下のコードを追記する

```properties
# H2組み込みDB
spring.datasource.url=jdbc:h2:mem:spring_security_sample;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.username=sa
spring.datasource.password=

# SQL出力
spring.jpa.show-sql=true

# SQL初期化
spring.sql.init.mode=always
spring.jpa.hibernate.ddl-auto=none

# H2コンソール
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

```



# 3. Userエンティティを作成する
`src/main/java/com/example/leave_request_workflow/entity/User.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.Getter;

@Entity
@Table(name = "users")
@Getter
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String email;
    private String password;
    private String name;
    private String roles;
}

```



# 4. Userリポジトリを作成する

`src/main/java/com/example/leave_request_workflow/repository/UserRepository.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.repository;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import com.example.leave_request_workflow.entity.User;

public interface UserRepository extends JpaRepository<User, Integer> {
    // emailをキーにして検索する
    Optional<User> findByEmail(String email);
}

```

# LoginUserDetailsを作成する。

`src/main/java/com/example/leave_request_workflow/config/LoginUserDetails.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.config;

import java.util.Arrays;
import java.util.Collection;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import com.example.leave_request_workflow.entity.User;
import lombok.EqualsAndHashCode;

@EqualsAndHashCode
public class LoginUserDetails implements UserDetails {
    private final String email;
    private final String password;
    private final String name;
    private final Collection<? extends GrantedAuthority> authorities;

    public LoginUserDetails(User user) {
        this.email = user.getEmail();
        this.password = user.getPassword();
        this.name = user.getName();
        this.authorities = Arrays.stream(user.getRoles().split(","))
                .map(role -> new SimpleGrantedAuthority(role)).toList();
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // ロールのコレクションを返す
        return authorities;
    }

    @Override
    public String getPassword() {
        // パスワードを返す
        return password;
    }

    @Override
    public String getUsername() {
        // ログイン名を返す
        return email;
    }

    public String getName() {
        // ユーザー名を返す
        return name;
    }

    @Override
    public boolean isAccountNonExpired() {
        // ユーザーが期限切れでなければtrueを返す
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        // ユーザーがロックされていなければtrueを返す
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        // パスワードが期限切れでなければtrueを返す
        return true;
    }

    @Override
    public boolean isEnabled() {
        // ユーザーが有効ならtrueを返す
        return true;
    }
}

```



# 5. LoginUserDetailServiceを作成する

`src/main/java/com/example/leave_request_workflow/config/LoginUserDetailService.java`を新規作成し、以下のコードを記述する

```java
package com.example.leave_request_workflow.config;

import java.util.Optional;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;
import com.example.leave_request_workflow.entity.User;
import com.example.leave_request_workflow.repository.UserRepository;

@Service
public class LoginUserDetailService implements UserDetailsService {
    private final UserRepository userRepository;

    public LoginUserDetailService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        Optional<User> _user = userRepository.findByEmail(email);
        return _user.map(user -> new LoginUserDetails(user))
                .orElseThrow(() -> new UsernameNotFoundException("not found email=" + email));
    }
}

```



# 6. SecurityConfigを作成する

`src/main/java/com/example/leave_request_workflow/config/SecurityConfig.java`を新規作成し、以下のコードを記述する。

```java
package com.example.leave_request_workflow.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class SecurityConfig {
    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // アクセス制御
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http.formLogin(login -> login // フォーム認証を使う
                .loginPage("/login") // ログイン認証が必要な際はこのページを表示する
                .defaultSuccessUrl("/dashboard", true) // ログイン成功後の遷移先
                .permitAll())

                .authorizeHttpRequests(authz -> authz.requestMatchers("/css/**").permitAll() // CSSは認証不要
                        .requestMatchers("/").permitAll() // トップページは認証不要
                        .anyRequest().authenticated() // 他は認証必要
                );

        return http.build();
    }
}

```



# 7. Userコントローラーを作成する
`src/main/java/com/example/leave_request_workflow/controller/UserController.java`を新規作成し、以下のコードを記述する
```java
package com.example.leave_request_workflow.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class UserController {
    // ログイン画面を表示
    @GetMapping("/login")
    public String login() {
        return "login";
    }

    // ダッシュボード画面を表示
    @GetMapping("/dashboard")
    public String dashboard() {
        return "dashboard";
    }
}


```



# 8. トップページを作成

HTMLファイル`src/main/resources/templates/index.html`を新規作成し、以下のコードを記述する。

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>トップページ</title>
</head>

<body>
    <h1>トップページ</h1>
    <!-- 未ログインの場合のみ表示 -->
    <a th:href="@{/login}" sec:authorize="!isAuthenticated()">
        ログイン
    </a>
</body>

</html>

```



# 9. ログインページを作成する

`src/main/resources/templates/login.html`を新規作成し、以下のコードを記述する
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>ログイン</title>
</head>

<body>
    <form th:action="@{/login}" method="post">
        <h3>ログインしてください。</h3>
        <div th:if="${param.error}">
            <div th:if="${session.containsKey('SPRING_SECURITY_LAST_EXCEPTION')}">
                <span th:text="${session.SPRING_SECURITY_LAST_EXCEPTION.message}"></span>
            </div>
        </div>
        <input type="text" name="username" placeholder="ユーザー名" required />
        <input type="password" name="password" placeholder="パスワード" required />
        <button name="Submit" value="Login" type="Submit">ログイン</button>
    </form>
</body>

</html>

```



# 10. ダッシュボードページを作成する

`src/main/resources/templates/dashboard.html`を新規作成し、以下のコードを記述する。

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>ダッシュボード</title>
</head>

<body>
    <h1>ダッシュボード</h1>
    <p>こんにちは、<span sec:authentication="principal.name"></span>さん。</p>
    <p>あなたの権限 =
        <!-- 管理者にのみ表示 -->
        <span sec:authorize="hasRole('ADMIN')">管理者</span>
        <!-- 一般ユーザーにのみ表示 -->
        <span sec:authorize="hasRole('USER')">一般ユーザー</span>
    </p>
    <form th:action="@{/logout}" method="post">
        <input type="submit" name="logout" value="ログアウト" />
    </form>
</body>

</html>

```



# 11. H2データベースにテーブルを作成する

`src/main/resources/schema.sql`を新規作成し、以下のコードを記述する

```sql
-- ユーザー
DROP TABLE IF EXISTS users; -- 既存のテーブルを削除する
CREATE TABLE users (
    id              BIGINT          PRIMARY KEY AUTO_INCREMENT,
    email           VARCHAR(100)    UNIQUE NOT NULL,
    password        VARCHAR(255)    NOT NULL,
    name            VARCHAR(100)    NOT NULL,
    roles           VARCHAR(100)
);
```



# 12. 初期データを投入する

`src/main/resources/data.sql`を新規作成し、以下のコードを記述する

```sql
-- ユーザー
INSERT INTO users(email, password, name, roles)
VALUES
('admin@example.com', '$2a$10$q08VsE/SN0No.2Ap62QsQOZa2yypv6reZkZ7C3oEABTy2xreKLRLW', 'admin', 'ROLE_ADMIN'),
('user@example.com', '$2a$10$q08VsE/SN0No.2Ap62QsQOZa2yypv6reZkZ7C3oEABTy2xreKLRLW', 'user', 'ROLE_USER');
```

これで、アプリを起動する度にデータがリセットされ、毎回以下2名分のテストユーザーが作成されるようになります。

上記、`data.sql`内の`$2a$10$q08VsE/SN0No.2Ap62QsQOZa2yypv6reZkZ7C3oEABTy2xreKLRLW`という文字列は、`password`という文字列を[Bcrypt Encrypt \- Bcrypt Hash Generator \- Online \- Browserling Web Developer Tools](https://www.browserling.com/tools/bcrypt)でbcrypt化したものです。

| ユーザー名  | パスワード |
| ------------- | ------------- |
| `admin@example.com`  | `password`  |
| `user@example.com`  | `password`  |


# 13. 動作確認

`./gradlew bootRun`コマンドでアプリを起動し、 http://localhost:8080/dashboard にアクセスしてみてください。

まだログインしていないので http://localhost:8080/login にリダイレクトされるはずです。

では、 http://localhost:8080/login のフォームに以下のどちらかのユーザー名とパスワードを入力し、ログインできるか試してください。

| ユーザー名  | パスワード |
| ------------- | ------------- |
| `admin@example.com`  | `password`  |
| `user@example.com`  | `password`  |

ログイン後、 http://localhost:8080/dashboard にリダイレクトされ、以下の画像のようにログインユーザーの情報が表示されれば成功です。

<img width="350" height="251" alt="スクリーンショット 2025-10-12 18 08 15" src="https://github.com/user-attachments/assets/201ddd5f-c264-43fe-914d-c4dd3a0facb3" />



# 参考リンク

* [Spring Security 6\.0 入門](https://zenn.dev/kktworks/books/spring_security_6_sample_book)