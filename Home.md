# Evaluation comments

## Workspace configuration

After spending some time configuring my Eclipse project for matching the code style, I found out a few inconstencies with dealing with withe spaces for array, method parameter declaration and annotation value. I also thought the @Override automatically added by Eclipse within my configuration was useful. Hence, I decided to make an initial commit (not in the master branch, but as a root commit for all my work) to deal with those minor issues.

## Issue 1 : Implementing an ImmutablePerson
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
* Drawbacks : It is a more complicated solution, and we create more objects, even though the memory footprint is still neglectable. 

