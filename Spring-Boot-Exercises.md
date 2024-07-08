Navigate to the repository here: https://github.com/varoonsahgal/blackjack-start

Clone it down and run the setup here: https://github.com/varoonsahgal/blackjack-start .  Note that you would want to use Java 11 to run the app.

Then, to run the game and play it - you can open up a terminal window on the Mac, and you can follow the directions here: https://github.com/varoonsahgal/blackjack-start

If you are not familiar with the rules of blackjack then read the rules here: https://github.com/varoonsahgal/blackjack-start?tab=readme-ov-file#rules-of-blackjack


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


# Building out a web view in Spring

## Step 1
Now that we've done an overview of the project, your goal is to add a web "view" using Spring Boot to the Blackjack game - because currently it can only be played in the console.  So, you will need to **create a new package called `adapter.in.web` for our web adapter**. This should live in the same `com.intuit.blackjack` package as our other adapter for the console view of the application.  

Remember that we are using hexagonal architecture here - where adapters essentially "adapt" the domain to their respective way of playing the game - whether it's the console or the web view.  This allows for re-use of the domain classes and a much better separation of concerns, along with making it easier to write better tests.

You will notice the `src/main/java/com/intuit/blackjack/BlackjackGameApplication.java` - this is the driving class for Spring boot as you can see from the annotation.

**_You need to:_** add a bean to this class - try to figure out what should be added as a bean.

Then, inside the web package that you create you will need to create a controller class and a web view



Note that we never actually defined component scanning explicitly. This is because @SpringBootApplication is already using the annotation. If we go to the @SpringBootApplication definition (In Intellij: View > Jump to Source), we'll see that is includes the @ComponentScan annotation.

By default, this scans classes in the same package or below. In our case, this is the com.baeldung.ls package and all the packages below it. If we want to scan a specific package, we can specify it using the basePackages attribute.





