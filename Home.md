# Evaluation comments

## Workspace configuration

After spending some time configuring my Eclipse project for matching the code style, I found out a few inconstencies with dealing with withe spaces for array, method parameter declaration and annotation value. I also thought the @Override automatically added by Eclipse within my configuration was useful. Hence, I decided to make an initial commit (not in the master branch, but as a root commit for all my work) to deal with those minor issues.

## Issue 1: Implementing an ImmutablePerson
As it was not quite clear to me weather what was asked was just to provide a natural way to create an ImmutablePerson for third party code or to completely prevent using a mutable Person, I decided to go for the safest, more restrictive second option.

### Rejected solutions
* There would have been a very simple solution : keep the class Person as it is, but just make its setters package protected. This way, for outsiders, the class is Immutable, and for us, provided we are in the same package, it is Mutable. I rejected that solution because it is better to make a specific class that really is Immutable as part of its contract, and it also seemed to be explicitly asked.

* Another possibility would have been to extend Person to make it immutable, by throwing exceptions in the setters. This is how it is done (but by using decoration) in the Collections.unmmodifiableXXX() methods. But It is better to have a Type-safe approach where you can discover problems at compile-time and not at runtime.

* Another possibility would have been to make Person extend ImmutablePerson and have the setters only in the subclass. But that would have implied making the fields protected instead of private in the ImmutablePerson superclass. It would then be possible for a third party to create another Mutable implementation doing the exact same thing in their own package even if our implementation is package protected. 
**That is still a good solution in my opinion, and it is fairly simple**.

### Chosen solution
* I decided to make Person an interface with just the read-only methods in the contract. It is anyway always a better solution for a third party to be able to use an interface, for instance because it breaks dependencies and allow for easier testing  on their behalf. 
* Both MutablePerson and ImmutablePerson implement the Person Interface. All the implementation logic is in MutablePerson, And ImmutablePerson is just a decorator that relies on the good implementation of MutablePerson (there is no code duplication). 
* Of course ImmutablePerson does not expose any setter method. Also, MutablePerson is package protected to avoid use from third parties.
* A static method in the interface acts as a factory for creating Person for the third party code, and it will create ImmutablePersons.
* Drawbacks: It is a more complicated solution, and we create more objects, even though the memory footprint is still neglectable. 

## Issue 2: Provide a persistence mechanism
### Rejected solutions
* Using simple Java serialization : It is simple, does not requires any new dependency but it would get tricky if we had more complicated objects. Also, the file it produces is not humanly readable.
* Using a NoSQL DB : That would be a good solution, but this is a very simple project and I imagine, the idea was to only need an executable JAR file and no need to install any other tool.
* Using a Relational SGDB, using Hibernate or a lower level API like JDBCTemplate : That is way too much of setup and dependencies for a simple project like that.
### Chosen solution
I decided to store the data in a single file (to be able to find all the data easily), and I decided to use JSON serialization because it is concise, easily parseable and human readable. To make things easier to implement, I added a dependency to Jackson. I modified the maven build to make a jar with dependencies to be able to execute the app with a single jar.
Please not that: 
* The implemented solution is not scalable (we load and rewrite the whole database (file) everytime we execute the app)
* The implemented solution is not Thread-Safe. If we were to use the PersonDAO within two threads at the same time, there would be big troubles. Same if we were to execute two instances of the app at the same time.
* The database file is in the app folder for simplicity, this is obviously not a good practice.
* I should have done many more Tests, especially a PersonDAOTest class would be really necessary.

## Issue 3: Modify copy Person of the original
Unlike String, dates are mutable Object (though through a deprecated API), so cloning the Date is necessary if we want to be safe. I added the test case that shows the problem.

## Issue 4: Execution of App should print Person fields in human readable way 
There are two possible interpretations to that issue:
* We want to print Person information for technical people, for debugging/logging purposes for instance.
* We want to print a Person object for end users, that want a really nice looking description.

I thought we were on the first case which implied 4 things:
* We can override the toString method which fits that purpose well.
* There's no need to worry about the formatting of the Date, otherwise I would have used a Date formatter.
* Even if a field is null, writing "null" in the description is acceptable
* Writing the id is useful (especially if we do a create and need the id for further modification)
In conclusion, I allowed myself to generate the toString content using Eclipse, because it is quick and simple :)

## Other improvements

### Branch "genderImprovement"
The gender was modelized as a String. It is very weak as each application user can use a different word, with different case or language to describe the gender. That makes or database hard to query and our business logic very weak. An enum is the obvious way to solve the issue.

### Branch "testImprovements"

* The AppTest was not unitary as it tested two very different outcomes in the same method. I splitted it in two, and used the  @Before and @After annotation for mutualizing the test setup and cleaning.
* I added a TestSuite which can be useful to test everything at once, while being in the development phase.

### Other possible improvements
* In the Person class, name shoud be split into firstName and lastName but I guess it was like that for the sake of the project simplicity. 
* The person id should be generated using another way but that depends on the persistence solution.
* The main app should use System.exit() with appropriate exit codes. But it was simpler to keep it like that, and it is not so much of an issue.
* The App class (being the main class !) would deserve a very good Javadoc.



