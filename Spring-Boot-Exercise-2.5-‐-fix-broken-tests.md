# Test errors in Blackjack code

Clone down the latest code here:

https://github.com/varoonsahgal/blackjack-start

Once you run `./mvnw verify`, you will notice that this test `playerDealtBetterHandThanDealerAndStandsThenPlayerBeatsDealer()` and this test `playerHitsAndGoesBustThenPlayerLoses()` both fail for essentially the same reasons.

Your job is to fix the errors.

# Using Mockito to fix the errors


Mockito is a popular Java framework used for creating mock objects in unit tests. When you use Mockito to create a mock of an interface like GameMonitor, it provides an implementation of that interface at runtime.

 The details of how to fix this are for you to figure out, but you should be able to refer to the Mockito docs to figure this out - https://site.mockito.org/



# What Mockito Does When Mocking an Interface

1. Mockito will create a dynamic implementation of the GameMonitor interface. 
2. No-op Implementations: By default, the methods of the mocked interface do nothing (they are no-ops). If a method returns a value, Mockito provides a default return value (e.g., null for objects, 0 for numeric types, false for boolean).
3. Method Tracking: Mockito keeps track of method calls made on the mock object. This allows you to verify interactions, such as whether a specific method was called, how many times it was called, and with what arguments.
4. Stubbed Responses: You can configure the mock object to return specific values when its methods are called. This is useful for setting up conditions in your tests.

Remember we don't have a concrete implementation of GameMonitor when running our domain-level tests, so we need a mock.  We would NOT however need a mock when running our adapter level tests.