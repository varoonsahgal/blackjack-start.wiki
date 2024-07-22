Using properties and values in a Spring application is a great way to externalize configuration, making your application more flexible and easier to manage.

Let's see how to use properties and values in our Blackjack application.

Like any casino table, we will add a minimum bet to our blackjack application.

First, add this to your application.properties file:

```java
# Game rules
game.minimumBet=10
```

Go ahead and create a `GameConfig` class, which will be used to bind configuration properties from the application.properties file.  It is part of the application's configuration and should be placed in a package that reflects its purpose.



So, Your GameConfig class should look like this:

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

This code will create a `GameConfig` bean which has `minimumBet` as a property within a configuration class.  So, the GameConfig class will be a Spring bean, and its properties (like minimumBet) will be populated with values from the external configuration (such as application.properties).

This means that `minimumBet` itself is not a bean, but `GameConfig` is!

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


The @Configuration annotation indicates that the class can be used by the Spring IoC container as a source of bean definitions. It is a specialized form of the @Component annotation, which allows for more fine-grained control over bean definitions.


# @ConfigurationProperties(prefix = "game")
The @ConfigurationProperties annotation is used to bind the properties defined in a properties file (namely, the application.properties or application.yml file) to a Java class. The prefix attribute specifies the prefix of the properties that should be bound to the fields of the class.

So, in this case any property defined in the application.properties file that starts with the word `game` is  automatically bound to a field in the GameConfig class.

# Key Points:
Property Binding: Automatically binds properties from a properties file to fields in a Java class.
Prefix: The prefix attribute specifies the prefix of the properties to bind.



