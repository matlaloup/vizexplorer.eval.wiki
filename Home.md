# Evaluation comments

## Workspace configuration

After spending some time configuring my Eclipse project for matching the code style, I found out a few inconstencies with dealing with withe spaces for array, method parameter declaration and annotation value. I also thought the @Override automatically added by Eclipse within my configuration was useful. Hence, I decided to make an initial commit (not in the master branch, but as a root commit for all my work) to deal with those minor issues.

## Issue 1 : Implementing an ImmutablePerson
As it was not quite clear to me weather what was asked was just to provide a natural way to create an ImmutablePerson for third party code or to completely prevent using a mutable Person, I decided to go for the safest, more restrictive second option.

### Rejected solutions
* There would have been a very simple solution : keep the class Person as it is, but just make its setters package protected. This way, for outsiders, the class is Immutable, and for us, provided we are in the same package, it is Mutable. I rejected that solution because it is better to make a specific class that really is Immutable as part of its contract, and it also seemed to be explicitly asked.


