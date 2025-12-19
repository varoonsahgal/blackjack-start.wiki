<!--
Navigate to the repository here: https://github.com/varoonsahgal/blackjack-start.    Clone the repo down.

The repo has a main branch but also a remote branch that you can use to play the game via the console.  You can do a `git checkout remotes/origin/consolepom` for that branch to see how to play the game via the console.

Then, run the setup here: https://github.com/varoonsahgal/blackjack-start?tab=readme-ov-file#setting-up-project .  Note that you would want to use Java 11 to run the app.

Then, to run the game and play it - read the same instructions on running the jar.

Finally, since we will be using the Spring boot version of the pom.xml you will need to do a `git checkout main` to go back to the main branch and from that branch you will start doing the exercises.

-->

If you are not familiar with the rules of blackjack then read the rules here: https://github.com/varoonsahgal/blackjack-start?tab=readme-ov-file#rules-of-blackjack


To start out this lab run these commands (first create a new directory on your machine you can call it something like `springhexstartercode`):


```
git clone https://github.com/varoonsahgal/blackjack-start.git
```

Then, we want a specific commit SHA and branch so do this:

```
git checkout -b spring-starter 0a324f5
```

## Maven pom.xml

Let's start by opening up the pom of our project here and see exactly how everything is set up.

First, we've defined the basic identifying information about our project: the _groupId_, _artifactId_, _version_ and then _packaging_:

```
 <groupId>com.intuit.blackjack</groupId>
  <artifactId>blackjack</artifactId>
  <version>1.0.1</version>
  <packaging>jar</packaging>
```

These have little impact on how we’ll build the project but they will determine the final output of that build, which is a _jar_ file.

Next, we have a core part of the pom here, namely the _parent_:

```
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.5.6</version>
    <relativePath/> <!-- lookup parent from repository -->
  </parent>
```

Of course, **we’re using the Boot parent here**, which defines dependencies, plugins, properties that our project will inherit.

This greatly simplifies the configuration of our project, as no longer have to define all these explicitly.  Note that spring boot starter parent itself does not actually download any dependencies - rather it defines configurations for Maven.

Now we’re reached the _dependencies_ section, which is where things get interesting.  Of note is this dependency:

```
  <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
```
As we've seen, this is a fully running, functional project.

This is because this one dependency is actually pulling in quite a large number of other artifacts using the transitive dependencies Maven functionality.

We can view all the transitive dependencies either by using the Dependency Hierarchy tab (inside an IDE), or with the Maven command:

```
$ mvn dependency:tree
```


By going through the IDE or console output, we see that among various artifacts, Spring Boot pulls the following ones:

```
ch.qos.logback:logback-classic:jar:1.2.3:compile
javax.annotation:javax.annotation-api:jar:1.3.2:compile
com.fasterxml.jackson.core:jackson-databind:jar:2.9.9.3:compile
org.hibernate.validator:hibernate-validator:jar:6.0.17.Final:compile
```

These are dependencies that allows us to use logging, annotation, serialization and database-related functionality that we'll usually need in any reasonable application. If we were using pure Spring, we would have to add those artifacts manually to our _pom.xml_.


Note that we never actually defined component scanning explicitly. This is because the @SpringBootApplication annotation is already using the annotation. If we go to the @SpringBootApplication definition (In Intellij: View > Jump to Source), we'll see that is includes the @ComponentScan annotation.

By default, this scans classes in the same package or below. In our case, this is the com.intuit.blackjack package and all the packages below it. If we want to scan a specific package, we can specify it using the basePackages attribute.






<html><head></head><body>
<hr><h1>Capstone Lab: Adding a Web Adapter to the Blackjack Application (Spring Boot)</h1><h2>Goal</h2><p>The Blackjack application currently supports <strong>one way of playing</strong>: the console.<br>In this lab, you will add a <strong>second adapter</strong> that allows the game to be played through a <strong>web browser</strong> using Spring Boot.</p><p>You will <strong>not</strong> change the domain logic.<br>You will <strong>not</strong> rewrite the game rules.</p><p>Instead, you will <strong>adapt the existing domain</strong> to a new delivery mechanism: the web.</p><p>This is the core idea of <strong>hexagonal architecture</strong>.</p><hr><h2>Architectural Reminder</h2><ul><li><p>The <strong>domain</strong> contains the game rules and state</p></li><li><p><strong>Adapters</strong> translate the domain to a specific interface (console, web, etc.)</p></li><li><p>Spring Boot is <strong>not the architecture</strong></p></li><li><p>Spring Boot is just a <strong>tool used by one adapter</strong></p></li></ul><p>Your job is to add a <strong>web adapter</strong> alongside the existing console adapter.</p><hr><h2>Step 1: Create the Web Adapter Package</h2><p>Create a new package:</p><pre><code>com.intuit.blackjack.adapter.in.web
</code></pre><p>This should live <strong>next to</strong>:</p><pre><code>com.intuit.blackjack.adapter.in.console
</code></pre><p>This reinforces that both console and web are <strong>peers</strong>, not layers above the domain.</p><hr><h2>Step 2: Identify the Composition Root for the Web Adapter</h2><p>You already have two ways to start the application:</p><ul><li><p><code inline="">Blackjack.java</code> → manual bootstrap (console)</p></li><li><p><code inline="">BlackjackGameApplication.java</code> → Spring Boot bootstrap (web)</p></li></ul><p>Open:</p><pre><code>src/main/java/com/intuit/blackjack/BlackjackGameApplication.java
</code></pre><p>You will see:</p><pre><code class="language-java">@SpringBootApplication
public class BlackjackGameApplication {

    public static void main(String[] args) {
        SpringApplication.run(BlackjackGameApplication.class, args);
    }
}
</code></pre><h3>Your task</h3><p>Add <strong>one or more Spring beans</strong> to this class that:</p><ul><li><p>Create the <strong>Game</strong></p></li><li><p>Wire it together with its dependencies</p></li><li><p>Make it available to the web adapter</p></li></ul><p>💡 <strong>Hint:</strong><br>Look at <code inline="">Blackjack.java</code>.<br>What objects does the console version create manually?</p><p>You are recreating that wiring — but this time, letting Spring manage it.</p><hr><h2>Step 3: Create the Web Controller</h2><p>Inside <code inline="">adapter.in.web</code>, create a controller:</p><pre><code>BlackjackController
</code></pre><p>Annotate it as a Spring MVC controller.</p><pre><code class="language-java">@Controller
public class BlackjackController {
</code></pre><hr><h3>Step 3a: Constructor Injection</h3><p>The controller should <strong>not create the Game itself</strong>.</p><p>Instead, it should receive whatever object you exposed as a bean in<br><code inline="">BlackjackGameApplication</code>.</p><pre><code class="language-java">public BlackjackController(Game game) {
    this.game = game;
}
</code></pre><p>⚠️ If you feel unsure what belongs here — that’s intentional.<br>This step forces you to think about <strong>who owns the Game</strong> in a web-based flow.</p><hr><h2>Step 4: Define the Web Endpoints</h2><p>Your controller must support the following interactions:</p>
Action | HTTP Method | Responsibility
-- | -- | --
Start game | GET or POST | Initialize the game
Show game | GET | Display current state
Hit | POST | Player hits
Stand | POST | Player stands
Done | GET | Show final outcome

<hr><h3>Required Controller Methods</h3><p>Add <strong>method stubs</strong> for the following:</p><pre><code class="language-java">@GetMapping("/")
public String startGame() {
    return "index";
}

@GetMapping("/game")
public String gameView(Model model) {
    // update model
    return "blackjack";
}

@PostMapping("/hit")
public String hitCommand(Model model) {
    // game.playerHits()
    return "redirect:/game";
}

@PostMapping("/stand")
public String standCommand() {
    // game.playerStands()
    return "redirect:/done";
}

@GetMapping("/done")
public String doneView(Model model) {
    // update model with outcome
    return "done";
}
</code></pre><p>Do <strong>not</strong> worry about the implementation yet.<br>Focus on <strong>mapping behavior to URLs</strong>.</p><hr><h2>Step 5: Understanding the Model (Important)</h2><p>Spring MVC automatically provides a <code inline="">Model</code> object to controller methods.</p><p>When you do:</p><pre><code class="language-java">model.addAttribute("gameView", someObject);
</code></pre><p>Spring:</p><ol><li><p>Creates the <code inline="">Model</code></p></li><li><p>Passes it into your controller method</p></li><li><p>Makes it available to the view (Thymeleaf)</p></li></ol><p>This is how <strong>controllers communicate with views</strong> without coupling.</p><hr><h2>Step 6: Create a View Model (Adapter Responsibility)</h2><p>Your domain objects (<code inline="">Game</code>, <code inline="">Hand</code>, <code inline="">Card</code>) are <strong>not view-friendly</strong>.</p><p>Instead of exposing them directly, you will create a <strong>view helper</strong>.</p><p>Create:</p><pre><code>adapter.in.web.GameView
</code></pre><hr><h3>GameView Skeleton</h3><pre><code class="language-java">public class GameView {

    private List&lt;String&gt; dealerCards;
    private List&lt;String&gt; playerCards;

    public static GameView of(Game game) {
        // Build a view-friendly representation of the game
    }

    private static String displayOf(Card card) {
        // Convert a Card into a displayable String
    }

    public List&lt;String&gt; getDealerCards() {
        return dealerCards;
    }

    public List&lt;String&gt; getPlayerCards() {
        return playerCards;
    }
}
</code></pre><hr><h3>Why this exists</h3><ul><li><p>This class <strong>belongs to the adapter</strong></p></li><li><p>It translates domain → view</p></li><li><p>The domain remains unaware of Spring, HTML, or HTTP</p></li></ul><p>This is hexagonal architecture <strong>in practice</strong>, not theory.</p><hr><h2>Step 7: Create the Views</h2><h3>1️⃣ Entry Page (<code inline="">index.html</code>)</h3><p>Location:</p><pre><code>src/main/resources/static/index.html
</code></pre><p>Purpose:</p><ul><li><p>Entry point to the game</p></li><li><p>Contains a “Start Game” button</p></li></ul><p>Example:</p><pre><code class="language-html">&lt;form action="/game" method="get"&gt;
  &lt;button type="submit"&gt;Start Game&lt;/button&gt;
&lt;/form&gt;
</code></pre><hr><h3>2️⃣ Game Page (<code inline="">blackjack.html</code>)</h3><p>Location:</p><pre><code>src/main/resources/templates/blackjack.html
</code></pre><p>This page should:</p><ul><li><p>Display dealer cards</p></li><li><p>Display player cards</p></li><li><p>Show buttons for:</p><ul><li><p>Hit</p></li><li><p>Stand</p></li></ul></li></ul><p>Use the <code inline="">Model</code> attributes populated in the controller.</p><hr><h3>3️⃣ Done Page (<code inline="">done.html</code>)</h3><p>Location:</p><pre><code>src/main/resources/templates/done.html
</code></pre><p>This page should:</p><ul><li><p>Display the final outcome</p></li><li><p>Show final hands</p></li><li><p>Read data from the Model</p></li></ul><hr><h2>Step 8: Wiring It Together</h2><p>In your controller:</p><ul><li><p>Call domain methods (<code inline="">playerHits</code>, <code inline="">playerStands</code>, etc.)</p></li><li><p>Convert <code inline="">Game</code> → <code inline="">GameView</code></p></li><li><p>Add it to the <code inline="">Model</code></p></li><li><p>Return the appropriate view name</p></li></ul><hr><h2>Final Checkpoint</h2><p>By the end of this lab:</p><ul><li><p>The domain has <strong>not changed</strong></p></li><li><p>Console play still works</p></li><li><p>A web UI exists <strong>alongside</strong> it</p></li><li><p>Spring Boot acts as an <strong>adapter</strong>, not the core</p></li></ul><p>You now have <strong>two ways to play the same game</strong>, backed by the same rules.</p><p>That is the payoff of hexagonal architecture.</p></body></html>

### Solution to this exercise:

In your current repository just run this command (you will likely have to commit your current changes on the branch):

```
git checkout -b webadaptersolution 5d01de5
```