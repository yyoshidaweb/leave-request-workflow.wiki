> [!CAUTION]
> 
> この記事は工事中です。参考にしないでください。


誰でも新規登録可能で、登録画面でラジオボタンにより権限を設定できる仕様です。
DBに保存したユーザーでログインできる構成になっています。


# 依存関係を追加する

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

# application.propertiesにH2関連の記述を追加する
1. `src/main/resources/application.properties`に以下のコードを追記する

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

# 3. トップページを作成
1. CSSファイル`src/main/resources/static/css/style.css`を新規作成し、以下のコードを記述する。

```css
@charset "UTF-8";
```
2. HTMLファイル`src/main/resources/templates/index.html`を新規作成し、以下のコードを記述する。

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<link th:href="@{/css/style.css}" rel="stylesheet">

<head>
    <meta charset="UTF-8">
    <title>トップページ</title>
</head>

<body>
    <h1>トップページ</h1>
</body>

</html>
```

# Userエンティティを作成する
1. `src/main/java/com/example/leave_request_workflow/entity/User.java`を新規作成し、以下のコードを記述する。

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

# Userリポジトリを作成する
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
1. `src/main/java/com/example/leave_request_workflow/config/LoginUserDetails.java`を新規作成し、以下のコードを記述する。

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

# LoginUserDetailServiceを作成する
1. `src/main/java/com/example/leave_request_workflow/config/LoginUserDetailService.java`を新規作成し、以下のコードを記述する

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

# セキュリティ設定ファイルを作成する
1. `src/main/java/com/example/leave_request_workflow/config/SecurityConfig.java`を新規作成し、以下のコードを記述する。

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
                .permitAll())

                .authorizeHttpRequests(authz -> authz
                        .requestMatchers("/css/**").permitAll() // CSSは認証不要
                        .requestMatchers("/").permitAll() // トップページは認証不要
                        .anyRequest().authenticated() // 他は認証必要
                );

        return http.build();
    }
}
```

# 参考リンク

* [Spring Security 6\.0 入門](https://zenn.dev/kktworks/books/spring_security_6_sample_book)