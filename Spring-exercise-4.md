Using properties and values in a Spring application is a great way to externalize configuration, making your application more flexible and easier to manage.

Let's see how to use properties and values in our Blackjack application.

Like any casino table, we will add a minimum bet to our blackjack application.

Go ahead and create a `GameConfig` class, which will be used to bind configuration properties from the application.properties file.  It is part of the application's configuration and should be placed in a package that reflects its purpose.

Your GameConfig class should look like this:

```java
package com.intuit.blackjack.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@Configuration
@ConfigurationProperties(prefix = "game")
public class GameConfig {

    private int minimumBet;

    // Getters and setters

    public int getMinimumBet() {
        return minimumBet;
    }

    public void setMinimumBet(int minimumBet) {
        this.minimumBet = minimumBet;
    }
}

```

In a typical Spring application, configuration classes are often placed in a separate package dedicated to configuration. This could be a package named config or configuration. This helps in keeping the configuration-related classes organized and separate from the business logic (domain) and other concerns (adapters).

The package structure will look something like this:

```
src/main/java/com/intuit/blackjack
    ├── config
    │   └── GameConfig.java
    ├── domain
    │   ├── Game.java
    │   ├── Deck.java
    │   └── Hand.java
    ├── adapter
    │   ├── in
    │   │   └── web
    │   │       └── BlackjackController.java
    │   └── out
    │       └── gamemonitor
    └── BlackjackGameApplication.java
```



