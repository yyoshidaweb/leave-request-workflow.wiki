Spring Boot + Spring Securityでユーザー登録・認証機能を作成します。

管理者も一般ユーザーも新規登録可能で、登録画面でラジオボタンにより権限を選択できる仕様です。

# ユーザー登録機能を実装する
## 依存関係を追加する
`build.gradle`ファイルの`dependencies`を以下のように変更する

`build.gradle`
```gradle
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.springframework.boot:spring-boot-starter-validation'
	compileOnly 'org.projectlombok:lombok'
	developmentOnly 'org.springframework.boot:spring-boot-devtools'
	runtimeOnly 'com.h2database:h2'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'org.springframework.security:spring-security-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

## Userエンティティ作成

`src/main/java/com/example/demo/entity/User.java`
```java
@Entity
@Table(name = "users")
public class User {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private String password;

    @Enumerated(EnumType.STRING)
    private Role role; // USER または ADMIN

    // getter/setter省略
}


public enum Role {
    ROLE_USER,
    ROLE_ADMIN
}
```

## UserRepository作成

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
}
```

## Security設定

`WebSecurityConfig.java`（Spring Security 6対応）

```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/register", "/css/**").permitAll() // 誰でもアクセス可
                .anyRequest().authenticated()
            )
            .formLogin(withDefaults())
            .logout(withDefaults());

        return http.build();
    }
}
```

## Controller作成

```java
@Controller
public class UserController {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserController(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    // ホームページ
    @GetMapping("/")
    public String home() {
        return "home"; // home.html
    }

    // 新規登録画面
    @GetMapping("/register")
    public String showRegistrationForm(Model model) {
        model.addAttribute("user", new User());
        return "register"; // register.html
    }

    // 登録処理
    @PostMapping("/register")
    public String registerUser(@ModelAttribute User user) {
        // パスワードをハッシュ化
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        userRepository.save(user);
        return "redirect:/login"; // 登録後にログイン画面へ
    }
}
```

## HTMLフォーム（register.html）

```html
<form action="/register" method="post">
  <label>ユーザー名：</label>
  <input type="text" name="username" required><br>

  <label>パスワード：</label>
  <input type="password" name="password" required><br>

  <label>権限：</label><br>
  <input type="radio" name="role" value="ROLE_USER" checked> 一般ユーザー<br>
  <input type="radio" name="role" value="ROLE_ADMIN"> 管理者<br>

  <button type="submit">登録</button>
</form>
```

## 参考リンク

* [Spring Boot ログイン画面 \- 公式サンプルコード](https://spring.pleiades.io/guides/gs/securing-web)
* [Spring Boot JPA でインメモリ H2 データアクセス \- 公式サンプルコード](https://spring.pleiades.io/guides/gs/accessing-data-jpa)
* [Spring Security 6\.0 入門](https://zenn.dev/kktworks/books/spring_security_6_sample_book)


# DBユーザーでログインできるようにする

## UserDetailsService 実装

`src/main/java/com/example/demo/service/CustomUserDetailsService.java`

```java
package com.example.demo.service;

import com.example.demo.entity.User;
import com.example.demo.repository.UserRepository;
import org.springframework.security.core.userdetails.*;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.stereotype.Service;

import java.util.Collections;

@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));

        // 権限を SimpleGrantedAuthority でラップ
        return new org.springframework.security.core.userdetails.User(
            user.getUsername(),
            user.getPassword(),
            Collections.singletonList(new SimpleGrantedAuthority(user.getRole().name()))
        );
    }
}
```

## Security設定に UserDetailsService を追加

`src/main/java/com/example/demo/config/WebSecurityConfig.java`

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http, CustomUserDetailsService userDetailsService) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/register", "/css/**").permitAll()
            .anyRequest().authenticated()
        )
        .formLogin(form -> form
            .loginPage("/login") // カスタムログインページを指定
            .permitAll()
        )
        .logout(withDefaults());

    // UserDetailsService とパスワードエンコーダを設定
    http.userDetailsService(userDetailsService);

    return http.build();
}
```

## カスタムログインページの作成（任意）

`src/main/resources/templates/login.html`

```html
<form action="/login" method="post">
  <label>ユーザー名：</label>
  <input type="text" name="username" required><br>

  <label>パスワード：</label>
  <input type="password" name="password" required><br>

  <button type="submit">ログイン</button>
</form>
```

## アプリ起動と動作確認

1. H2 DB を起動（インメモリなので特別操作は不要）
2. `/register` からユーザーを新規作成
3. `/login` ページで登録したユーザー名とパスワードを入力
4. ログイン成功で `/`（ホームページ）にリダイレクト

## 参考リンク

* [[Spring Security 6: UserDetailsService の使い方](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details.html)](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details.html)
* [[Spring Boot + JPA で DB 認証を設定する公式サンプル](https://spring.pleiades.io/guides/gs/securing-web/)](https://spring.pleiades.io/guides/gs/securing-web/)

# 管理者のみ新規ユーザー作成可能にする場合

* `/admin/**` パスにアクセス制御を設定
* `@PreAuthorize("hasRole('ADMIN')")` をControllerメソッドに追加