# Clearing the Game state

Currently, our Blackjack application can only be played once.  If you want to play again, you would have to restart the server to clear out the Game bean.

So, our goal is to clear out the game state and add a button on the "done" page such that users can play again.  Go ahead and add a button called "Play New Game" and have it live inside a form element and do a POST.  It should be handled by your controller.

# Step 0.5 Add a reset method

We will also need a method to reset and clear the current dealerHand and playerHand.  Go ahead and add a method called `reset` to the Game domain class.  Since other adapters may want to use this method, it's appropriate that it lives in our pure domain class.

# Step 0.6 Invoke the reset method
Now, when someone clicks the `Play New Game` button, you will need to handle that in your controller and invoke the `reset` method defined in `Game`.

Get all the functionality for reset appropriately wired up before moving on to the next section.

#  Using Prototype Beans

By default, the scope of a bean is singleton - our Game bean is actually a singleton.  What does that mean?  Well, a singleton bean has these 3 characteristics:

1. Single Instance: Only one instance of the bean is created and managed by the Spring container.
2. Shared Instance: The same instance is reused throughout the application whenever the bean is required.
3. Default Scope: Singleton is the default bean scope in Spring. If no scope is explicitly specified, Spring treats the bean as a singleton.

So, earlier we used a singleton bean to achieve our objective.  Now, you want to use a `prototype` bean to see the difference.  Here are the steps to follow:


# Step 1: Change the Scope of the Game Bean
Go ahead and update the configuration to define the Game bean with prototype scope.

You can add this underneath the Bean annotation for Game:

```java
@Scope("prototype")
```

Some more details on prototype scoped beans:
Spring does not manage the complete lifecycle of a prototype bean: the container instantiates, configures, decorates and otherwise assembles a prototype object, hands it to the client and then has no further knowledge of that prototype instance. It is the responsibility of the client code to clean up prototype scoped objects and release any expensive resources that the prototype bean(s) are holding onto.

# Step 2: Update the Controller to Use ObjectFactory

Inject ObjectFactory<Game> into your controller.

What is `ObjectFactory`? 

`ObjectFactory` is a Spring framework interface used to retrieve beans from the Spring IoC container. It provides a way to get a new instance of a bean whenever needed, especially useful for prototype-scoped beans.

Use Google to help you with this.  This SO article and the Spring docs should help: https://stackoverflow.com/questions/6136261/how-to-produce-prototype-objects-from-singleton-design-help-needed



# Step 3: Modify your controller 
Go ahead and modify your controller to use ObjectFactory to get a new instance of the Game bean when starting a new game.




