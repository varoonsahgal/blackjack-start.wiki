# Clearing the Game state

Currently, our Blackjack application can only be played once.  If you want to play again, you would have to restart the server to clear out the Game bean.

So, our goal is to clear out the game state and add a button on the "done" page such that users can play again.  Go ahead and add a button called "Play New Game" and have it live inside a form element and do a POST.  It should be handled by your controller.

# Add a reset method

We will also need a method to reset and clear the current dealerHand and playerHand.  Go ahead and add a method called `reset` to the Game domain class.  Since other adapters may want to use this method, it's appropriate that it lives in our pure domain class.

# Invoke the reset method
Now, when someone clicks the `Play New Game` button, you will need to handle that in your controller and invoke the `reset` method defined in `Game`.

#  Using Prototype Beans

By default, the scope of a bean is singleton, which means that 

Objective: Enhance the Blackjack application to use prototype beans to manage game state and allow starting a new game without restarting the server.

Step 1: Change the Scope of the Game Bean
Update the configuration to define the Game bean with prototype scope.
Step 2: Update the Controller to Use ObjectFactory
Inject ObjectFactory<Game> into your controller.
Modify your controller to use ObjectFactory to get a new instance of the Game bean when starting a new game.


