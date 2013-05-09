# Fat Interfaces and Emulated Mixins #

Unlike in many other APIs, the AutomataLib interfaces were chosen to be rather "fat". For example, the `DeterministicTransitionSystem` ([source](), [javadoc]()) interface declares (among others) the following three methods:
* `T getTransition(S state, I input)`, retrieving the transition (if existent) for a given input
* `S getSuccessor(T transition)`, retrieving the successor state from an existing transition
* `S getSuccessor(S state, I input)`, retrieving the successor state (if existent) for a given input

It is pretty obvious that the last of the three methods is redundant, from a strict perspective. It could, for example, be realized as follows:
```java
S getSuccessor(S state, I input) {
    T transition = getTransition(state, input);
    return (transition != null) ? getSuccessor(transition) : null;
}
```
Removing this method would save a few lines in `DeterministicTransitionSystem` implementations. However, there are two reasons why we decided against that.

## Efficiency ##




## Emulated Mixins to Ease Implementation ##

As pointed out above, the chosen approach leaves programmers with (sometimes considerably) more work implementing interface methods. A standard solution to this issue is to declare an abstract base class implementing the considered interface, and extending this base class instead of implementing the interface directly. However, as Java (for good reasons) does not support multiple inheritance when it 