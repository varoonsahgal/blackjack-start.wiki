# Step 1: Setting up Spring Security

Let's explore Spring Security.  Note that there may be points in this exercise where you have to troubleshoot something - try it and if you get stuck reach out!

First, you need to add Spring Security dependencies to your pom.xml.

```java
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Step 2: Configuring In-Memory Authentication

Next, configure in-memory authentication to manage user roles and credentials.

## Security Configuration Class
Create a class SecurityConfig to configure Spring Security.

```java
package com.intuit.blackjack.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.inMemoryAuthentication()
            .withUser("user").password(passwordEncoder().encode("password")).roles("USER")
            .and()
            .withUser("admin").password(passwordEncoder().encode("admin")).roles("ADMIN");
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/").permitAll()
            .antMatchers("/game/**").hasRole("USER")
            .antMatchers("/admin/**").hasRole("ADMIN")
            .and()
            .formLogin().loginPage("/login").permitAll()
            .and()
            .logout().permitAll();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}

```

# Step 3: Securing the Endpoints

Ensure that only authenticated users can access specific endpoints.

## Modify Controller to Secure Endpoints

Update the controller to reflect the new security constraints.

```java
package com.intuit.blackjack.adapter.in.web;

import com.intuit.blackjack.domain.Game;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class BlackjackController {

    @Autowired
    private ApplicationContext applicationContext;
    private Game game;

    @Autowired
    public BlackjackController(Game game) {
        this.game = game;
    }

    @PostMapping("/start-game")
    public String startGame(@RequestParam int bet, Model model) {
        game = applicationContext.getBean(Game.class);
        try {
            game.setBet(bet);
            game.initialDeal();
            model.addAttribute("bet", bet);
        } catch (IllegalArgumentException e) {
            model.addAttribute("error", e.getMessage());
            return "index";
        }
        return "redirect:/game";
    }

    @PostMapping("/hit")
    public String hit() {
        game.playerHits();
        return redirectBasedOnStateOfGame();
    }

    @PostMapping("/stand")
    public String standCommand() {
        game.playerStands();
        return redirectBasedOnStateOfGame();
    }

    @GetMapping("/done")
    public String doneView(Model model) {
        populateWithGameView(model);
        model.addAttribute("outcome", game.determineOutcome());
        model.addAttribute("bet", game.getBet());
        return "done";
    }

    @GetMapping("/game")
    public String gameView(Model model) {
        populateWithGameView(model);
        return "blackjack";
    }

    @PostMapping("/startNewGame")
    public String startNewGame() {
        game = applicationContext.getBean(Game.class);
        return "redirect:/";
    }

    private void populateWithGameView(Model model) {
        model.addAttribute("gameView", GameView.of(game));
    }

    private String redirectBasedOnStateOfGame() {
        if (game.isPlayerDone()) {
            return "redirect:/done";
        }
        return "redirect:/game";
    }
}
```

Step 4: Implementing Role-Based Access Control

We'll add a new controller for admin-specific actions and restrict access to it based on roles.

## Admin Controller
Create a controller AdminController for admin-specific actions.


```java
package com.intuit.blackjack.adapter.in.web;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class AdminController {

    @GetMapping("/admin/dashboard")
    public String adminDashboard() {
        return "admin/dashboard";
    }
}

```

## Admin Dashboard Page

Create a simple HTML page for the admin dashboard at `src/main/resources/templates/admin/dashboard.html`:

```java
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Admin Dashboard</title>
</head>
<body>
<h1>Admin Dashboard</h1>
<p>Only accessible by users with the ADMIN role.</p>
<a href="/">Back to Home</a>
</body>
</html>


```

# Step 5: Customizing the Login Page

Create a custom login page to replace the default one provided by Spring Security.

## Login Page

Create login.html at `src/main/resources/templates/login.html`.

```java
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
</head>
<body>
<h1>Login</h1>
<form method="post" action="/login">
    <div>
        <label for="username">Username:</label>
        <input type="text" id="username" name="username" required>
    </div>
    <div>
        <label for="password">Password:</label>
        <input type="password" id="password" name="password" required>
    </div>
    <div>
        <button type="submit">Login</button>
    </div>
</form>
</body>
</html>

```

# Step 6: Testing the Application

1. Run the Application: Start your Spring Boot application.
2. Access the Application: Open a browser and navigate to http://localhost:8080.
3. Login: Attempt to access a secured page (e.g., http://localhost:8080/game). You should be redirected to the login page.
4. Use Credentials:
User: user/password
Admin: admin/admin
5. Admin Access: Navigate to http://localhost:8080/admin/dashboard with the admin credentials to access the admin dashboard.




