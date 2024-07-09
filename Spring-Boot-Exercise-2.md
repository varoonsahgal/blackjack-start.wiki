# Adding Persistence to our Blackjack Application

Thus far, we have added a web "adapter" to our Blackjack application.  Now, what if we want to persist the results of a single game of blackjack in a database?

Let's explore that.

First, a question: would you want to modify the domain classes to persist data?  Perhaps we could add an @Entity annotation to one of our domain classes? Think about why or why not...

The answer is no we would not want to do that, because then we would be essentially making our domain classes "impure", and they would only be able to be used by our web adapter and not our console adapter (and that includes any future adapters).

So, how would we persist data while retaining the purity of our domain classes??

Essentially, this is what we are trying to accomplish at a high level - where persistence/databases are considered "infrastructure":

<img width="1220" alt="Screenshot 2024-07-09 at 12 38 51 PM" src="https://github.com/varoonsahgal/blackjack-start/assets/25653204/1c6960f9-c834-4029-8826-a17a5cb03b45">

[Source Here](https://www.baeldung.com/hexagonal-architecture-ddd-spring)


Well, we would use something called a DTO

