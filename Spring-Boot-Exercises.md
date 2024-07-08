Navigate to the repository here: https://github.com/varoonsahgal/blackjack-start

Clone it down and run the setup here: https://github.com/varoonsahgal/blackjack-start .  Note that you would want to use Java 11 to run the app.

Then, to run the game and play it - you can open up a terminal window on the Mac, and you can follow the directions here: https://github.com/varoonsahgal/blackjack-start

If you are not familiar with the rules of blackjack then read the rules here: https://github.com/varoonsahgal/blackjack-start?tab=readme-ov-file#rules-of-blackjack

# Building out a web view in Spring

## Step 1
You will need to add a new package called `adapter.in.web` for our web adapter. This should live in the same `com.intuit.blackjack` package as our other adapter for the console view of the application.  

Remember that we are using hexagonal architecture here - where adapters essentially "adapt" the domain to their respective way of playing the game - whether it's the console or the web view.  This allows for re-use of the domain classes and a much better separation of concerns, along with making it easier to write better tests.





