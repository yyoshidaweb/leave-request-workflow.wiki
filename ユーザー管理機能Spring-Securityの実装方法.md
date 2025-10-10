> [!CAUTION]
> 
> この記事は工事中です。参考にしないでください。


管理者も一般ユーザーも新規登録可能で、登録画面でラジオボタンにより権限を選択できる仕様です。
DBに保存したユーザーでログインできる構成になっています。

---

## 1. 依存関係を追加する

`build.gradle` の `dependencies` に以下を追加します。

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

---

## 2. Userエンティティ作成

`src/main/java/com/example/demo/entity/User.java`

```java
package com.example.demo.entity;

import jakarta.persistence.*;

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

---

## 3. UserRepository 作成

`src/main/java/com/example/demo/repository/UserRepository.java`

```java
package com.example.demo.repository;

import com.example.demo.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
}
```

---

## 4. セキュリティ設定

`src/main/java/com/example/demo/config/WebSecurityConfig.java`

```java
package com.example.demo.config;

import com.example.demo.service.CustomUserDetailsService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

import static org.springframework.security.config.Customizer.withDefaults;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;

@Configuration
@EnableWebSecurity
public class WebSecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http, CustomUserDetailsService userDetailsService) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/register", "/css/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .permitAll()
            )
            .logout(withDefaults());

        http.userDetailsService(userDetailsService);

        return http.build();
    }
}
```

---

## 5. UserDetailsService 実装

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

        return new org.springframework.security.core.userdetails.User(
            user.getUsername(),
            user.getPassword(),
            Collections.singletonList(new SimpleGrantedAuthority(user.getRole().name()))
        );
    }
}
```

---

## 6. Controller 作成

`src/main/java/com/example/demo/controller/UserController.java`

```java
package com.example.demo.controller;

import com.example.demo.entity.User;
import com.example.demo.repository.UserRepository;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
public class UserController {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserController(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @GetMapping("/")
    public String home() {
        return "home"; // home.html
    }

    @GetMapping("/register")
    public String showRegistrationForm(Model model) {
        model.addAttribute("user", new User());
        return "register"; // register.html
    }

    @PostMapping("/register")
    public String registerUser(@ModelAttribute User user) {
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        userRepository.save(user);
        return "redirect:/login"; // 登録後にログイン画面へ
    }
}
```

---

## 7. HTML フォーム（register.html）

`src/main/resources/templates/register.html`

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

---

## 8. カスタムログインページ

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

---

## 9. アプリ起動と動作確認

1. H2 DB はインメモリなので特別操作不要
2. `/register` でユーザーを新規作成
3. `/login` で登録したユーザー名・パスワードでログイン
4. 成功すると `/`（ホームページ）にリダイレクト

---

## 10. 管理者のみ新規ユーザー作成可能にする場合

* `/admin/**` パスにアクセス制御を設定
* Controller メソッドに `@PreAuthorize("hasRole('ADMIN')")` を追加

---

## 11. 参考リンク

* [[Spring Boot ログイン画面 公式サンプルコード](https://spring.pleiades.io/guides/gs/securing-web)](https://spring.pleiades.io/guides/gs/securing-web)
* [[Spring Boot JPA でインメモリ H2 データアクセス 公式サンプルコード](https://spring.pleiades.io/guides/gs/accessing-data-jpa)](https://spring.pleiades.io/guides/gs/accessing-data-jpa)
* [[Spring Security 6 入門](https://zenn.dev/kktworks/books/spring_security_6_sample_book)](https://zenn.dev/kktworks/books/spring_security_6_sample_book)
* [[Spring Security 6: UserDetailsService の使い方](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details.html)](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details.html)

---