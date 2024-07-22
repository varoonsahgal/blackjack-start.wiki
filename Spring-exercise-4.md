Using properties and values in a Spring application is a great way to externalize configuration, making your application more flexible and easier to manage.

Let's see how to use properties and values in our Blackjack application.

Like any casino table, we will add a minimum bet to our blackjack application.

# Step 1 - add a GameConfig class and update the application.properties file

First, add this to your application.properties file - this sets the minimum bet to $10:

```java
# Game rules
game.minimumBet=10
```

Go ahead and create a `GameConfig` class, which will be used to grab configuration values from the application.properties file.  It is part of the application's configuration and should be placed in a package that reflects its purpose.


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

Some key points here are:
1. Property Binding: Automatically binds properties from a properties file to fields in a Java class.
2. Prefix: The prefix attribute specifies the prefix of the properties to bind.

# Step 2: Inject the Configuration Class into the Game Class
We are not going to give you the code for this, but you want to inject the Configuration Class (`GameConfig`) into the Game Class.  Hint: Use the Game constructor to do this.

# Step 3: Update the Controller to Handle Bets

Update your controller to handle bets and pass the bet amount to the initialDeal method.


# Step 4: Update the View to Handle Bets

Update your view (the game.html page) to include a form for entering the bet amount.  You can keep using Thymeleaf or feel free to add a React view layer as well.




# Summary of Steps
1. Define Property: Added game.minimumBet to application.properties.
2. Bind Property: Created GameConfig class to bind the property.
3. Inject Config: Injected GameConfig into the Game class and used the minimum bet property.
4. Update Controller: Updated the controller to handle bets and pass the bet amount to the initialDeal method.
5. Update View: Updated the view to include a form for entering the bet amount.




