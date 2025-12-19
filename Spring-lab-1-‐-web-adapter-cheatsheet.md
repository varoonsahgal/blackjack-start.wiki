---

# Cheat Sheet: Web Adapter for Blackjack (Spring Boot)

## Big Picture (Read First)

You are adding a **new adapter** to an existing hexagonal system.

* Domain stays unchanged
* Console adapter continues to work
* Spring Boot powers a **web adapter**
* The web adapter translates HTTP → domain → view

Spring Boot is used for:

* object wiring
* request routing
* view rendering

Spring Boot is **not** used for:

* game rules
* state transitions
* domain logic

---

## 1. Web Adapter Package

Create:

```
com.intuit.blackjack.adapter.in.web
```

This mirrors:

```
com.intuit.blackjack.adapter.in.console
```

Adapters are siblings.

---

## 2. Composition Root (Spring Boot)

Open:

```
BlackjackGameApplication.java
```

Add beans that mirror what `Blackjack.java` does manually.

### Reference (console bootstrap)

```java
Game game = new Game(new Deck());
ConsoleGame consoleGame = new ConsoleGame(game);
```

### Spring Boot version

```java
@SpringBootApplication
public class BlackjackGameApplication {

    @Bean
    public Deck deck() {
        return new Deck();
    }

    @Bean
    public Game game(Deck deck) {
        return new Game(deck);
    }

    public static void main(String[] args) {
        SpringApplication.run(BlackjackGameApplication.class, args);
    }
}
```

✔ Domain is unchanged
✔ Spring manages lifecycle
✔ Game is injectable

---

## 3. Web Controller

Create:

```
BlackjackController
```

### Controller skeleton

```java
@Controller
@RequestMapping("/blackjack")
public class BlackjackController {

    private final Game game;

    public BlackjackController(Game game) {
        this.game = game;
    }
}
```

Constructor injection ensures:

* controller does not create domain objects
* domain ownership remains outside the adapter

---

## 4. Controller Endpoints (Nearly Complete)

```java
@GetMapping("/")
public String startGame() {
    return "index";
}

@GetMapping("/game")
public String gameView(Model model) {
    model.addAttribute("game", GameView.of(game));
    return "blackjack";
}

@PostMapping("/start")
public String start() {
    game.initialDeal();
    return "redirect:/blackjack/game";
}

@PostMapping("/hit")
public String hit() {
    game.playerHits();
    return "redirect:/blackjack/game";
}

@PostMapping("/stand")
public String stand() {
    game.playerStands();
    game.dealerTurn();
    return "redirect:/blackjack/done";
}

@GetMapping("/done")
public String done(Model model) {
    model.addAttribute("game", GameView.of(game));
    model.addAttribute("outcome", game.determineOutcome().displayString());
    return "done";
}
```

---

## 5. Why `redirect:` Is Used

* Prevents duplicate submissions
* Keeps URLs meaningful
* Separates commands from views

This is a standard MVC pattern.

---

## 6. View Model (`GameView`)

Location:

```
adapter.in.web.GameView
```

### Full reference implementation

```java
public class GameView {

    private final List<String> dealerCards;
    private final List<String> playerCards;

    private GameView(List<String> dealerCards, List<String> playerCards) {
        this.dealerCards = dealerCards;
        this.playerCards = playerCards;
    }

    public static GameView of(Game game) {
        List<String> dealer =
                game.dealerHand().cards().stream()
                        .map(GameView::displayOf)
                        .toList();

        List<String> player =
                game.playerHand().cards().stream()
                        .map(GameView::displayOf)
                        .toList();

        return new GameView(dealer, player);
    }

    private static String displayOf(Card card) {
        return card.rank().display() + card.suit().symbol();
    }

    public List<String> getDealerCards() {
        return dealerCards;
    }

    public List<String> getPlayerCards() {
        return playerCards;
    }
}
```

✔ Domain untouched
✔ View-friendly representation
✔ Adapter owns formatting

---

## 7. Views

### index.html (static)

```
src/main/resources/static/index.html
```

```html
<form action="/blackjack/start" method="post">
  <button type="submit">Start Game</button>
</form>
```

---

### blackjack.html (Thymeleaf)

```
src/main/resources/templates/blackjack.html
```

```html
<h2>Dealer</h2>
<ul>
  <li th:each="card : ${game.dealerCards}" th:text="${card}"></li>
</ul>

<h2>Player</h2>
<ul>
  <li th:each="card : ${game.playerCards}" th:text="${card}"></li>
</ul>

<form action="/blackjack/hit" method="post">
  <button type="submit">Hit</button>
</form>

<form action="/blackjack/stand" method="post">
  <button type="submit">Stand</button>
</form>
```

---

### done.html

```
src/main/resources/templates/done.html
```

```html
<h2 th:text="${outcome}"></h2>

<h3>Final Hands</h3>

<h4>Dealer</h4>
<ul>
  <li th:each="card : ${game.dealerCards}" th:text="${card}"></li>
</ul>

<h4>Player</h4>
<ul>
  <li th:each="card : ${game.playerCards}" th:text="${card}"></li>
</ul>
```

---

## 8. What Spring MVC Is Doing For You

When a controller method includes:

```java
public String gameView(Model model)
```

Spring:

1. Creates the `Model`
2. Injects it
3. Exposes attributes to Thymeleaf
4. Resolves the template name
5. Renders HTML

You write **no glue code**.

---

## 9. Key Architectural Takeaways

* Same domain, multiple adapters
* Console and web coexist
* Spring is optional, not required
* UI concerns live at the edges

This is hexagonal architecture **working**, not just described.

---

## 10. If Something Breaks

* Check URLs vs mappings
* Check template names
* Check Model attribute names
* Confirm domain methods are called only in controllers
* Confirm no Spring annotations exist in the domain

---

### Final Thought

If you removed Spring Boot tomorrow, the game would still work.

That’s the point.
