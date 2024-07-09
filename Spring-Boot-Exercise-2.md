# Adding Persistence to our Blackjack Application

Thus far, we have added a web "adapter" to our Blackjack application.  Now, what if we want to persist the results of a single game of blackjack in a database?

Let's explore that.


# Goal
Using the Port concept from Hexagonal Architecture, we'll create an interface to define how the information will be sent to the external service.

# Create a Port - an interface

Create a new interface that will define our ideal way to communicate with the external service. Add the following interface to the com.intuit.blackjack.domain.port package - create the package as well:

``` java
public interface GameMonitor {
  void roundCompleted(Game game);
}
```

An implementation will be passed in to the Game class, so modify its constructor to accept a GameMonitor reference. Since we already have a constructor that takes a parameter, we'll create a two-argument constructor.

```java
// add to Game.java
private GameMonitor gameMonitor;

public Game(Deck deck, GameMonitor gameMonitor) {
  // assign Deck & GameMonitor to private final fields
}
```



First, a question: would you want to modify the domain classes to persist data?  Perhaps we could add an @Entity annotation to one of our domain classes? Think about why or why not...

The answer is no we would not want to do that, because then we would be essentially making our domain classes "impure", and they would only be able to be used by our web adapter and not our console adapter (and that includes any future adapters).

So, how would we persist data while retaining the purity of our domain classes??

Essentially, this is what we are trying to accomplish at a high level - where persistence/databases are considered "infrastructure":

<img width="1220" alt="Screenshot 2024-07-09 at 12 38 51 PM" src="https://github.com/varoonsahgal/blackjack-start/assets/25653204/1c6960f9-c834-4029-8826-a17a5cb03b45">

[Source Here](https://www.baeldung.com/hexagonal-architecture-ddd-spring)


Well, we would need a few things:

1. DTO (Data Transfer Object): This will represent the data structure used to transfer data between the layers of the application.  In our case, our DTO will have the details of the game outcome - so something like this:

```
public class GameResultDto {
    private final String playerName;
    private final String outcome;
    private final String playerHandValue;
    private final String dealerHandValue;     
}
```

The DTO should live outside the domain of course, in an adapter package.  So, put it in an `adapter.out.gamepersist` subpackage.

2. Port: An interface that defines the operations related to persisting and retrieving data. It will reside in the domain layer.

The problem is that the adapter


3. Adapter: The implementation of the port that uses JPA to persist and retrieve data. It will reside in the infrastructure layer.

We would need a concrete implementation of 


