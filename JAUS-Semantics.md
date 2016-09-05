https://github.com/kframework/jaus-semantics

## Under-specified Behaviors

The standard document failed to specify several behaviors (i.e., entry/exit actions, push/pop transitions, default states, and transition precedence) when states are nested in more than two depths.

### Entry/exit actions for nested states

Spec says (in p34):
> If a transition results in a nested state being entered, the entry and exit actions of the super-states are executed in the order of the nesting ...

but it is not clear what 'the order of the nesting' means.

Example:

```xml
<state name='S0'>
  <entry> <action name='InS0' /> </entry>
  <exit> <action name='OutS0' /> </exit>
  <state name='S00'>
    <entry> <action name='InS00' /> </entry>
    <exit> <action name='OutS00' /> </exit>
  </state>
</state>
<state name='S1'>
  <entry> <action name='InS1' /> </entry>
  <exit> <action name='OutS1' /> </exit>
  <state name='S10'>
    <entry> <action name='InS10' /> </entry>
    <exit> <action name='OutS10' /> </exit>
  </state>
</state>
```

Which sequence of entry/exit actions will be executed for a simple transition from `S00` to `S10`?  
_[Our semantics took the first interpretation.]_

1. `OutS00 ~> OutS0 ~> InS1 ~> InS10`
1. `OutS0 ~> OutS00 ~> InS1 ~> InS10`

Similarily, 
which sequence of entry/exit actions will be executed for a push transition from `S00` to `S10` followed by a pop?  
_[Our semantics took the first interpretation.]_

1. `InS1 ~> InS10` followed by `OutS10 ~> OutS1`
1. `InS1 ~> InS10` followed by `OutS1 ~> OutS10`




### Entry/exit actions for push/pop transitions across nested states

Examples:

```xml
<state name='S0'>
  <entry> <action name='InS0' /> </entry>
  <exit> <action name='OutS0' /> </exit>
  <state name='S00'>
    <entry> <action name='InS00' /> </entry>
    <exit> <action name='OutS00' /> </exit>
  </state>
  <state name='S01'>
    <entry> <action name='InS01' /> </entry>
    <exit> <action name='OutS01' /> </exit>
  </state>
</state>
<state name='S1'>
  <entry> <action name='InS1' /> </entry>
  <exit> <action name='OutS1' /> </exit>
</state>
```

Which sequence of entry/exit actions will be executed for a simple transition from `S00` to `S10`? (Ignore the dots.)  
_[Our semantics took the first interpretation.]_

1. `OutS00 ~> ................ InS01`
1. `OutS00 ~> OutS0 ~> InS0 ~> InS01`

The first one seems natural at the first sight, since the second one introduces the seemingly redundant actions.
However, it becomes no longer natural when a pop transition is involed.
For example, suppose a sequence of transitions:
starting from `S00`,
a push transition to `S01`, followed by
a normal transition to `S1`, followed by
a pop.
Which sequence of entry/exit actions will be executed for this sequence of transitions? (Ignore the dots.)  
_[Our semantics took the first interpretation.]_

1. `....... InS01` followed by `OutS01 ~> OutS0 ~> InS1` followed by `OutS1`
1. `InS0 ~> InS01` followed by `OutS01 ~> OutS0 ~> InS1` followed by `OutS1`

In this case the second interpretation seems natural,
since the first one has a problem of the unbalanced exit action `OutS0`.

These two examples imply the conflicting interpretations, thus no natural interpretation exists.




### Transition inheritance for nested states

If no transition is matched in the current (nested) state, it is natural to consider transitions of its parent state, if any.

Example:

```xml
<state name='S0'>
  <transition name='T1'> ... </transition>
  <state name='S00'>
    <transition name='T2'> ... </transition>
  </state>
</state>
```

If the current state is `S00` but the transition `T2` is not matched, it is natural to consider `T1`.
The example shown in Section 8 coincides with this interpretation, 
but it is not explicitly specified in the standard document.



### Transition precedence for nested states with default states

A default state is nothing but a list of transitions that will be inherited by other (ordinary) states.
Thus, if no transition in the current state is matched, transitions of the default state of the parent should be considered before the parent transitions.

Example:

```xml
<state name='S0'>
  <transition name='T1'> ... </transition>
  <state name='S00'>
    <transition name='T2'> ... </transition>
  </state>
  <default_state>
    <transition name='T3'> ... </transition>
  </default_state>
</state>
```

Suppose the current state is `S00` and `T2` is not matched.
Then `T3` and `T1` are considered in that order.

Thus, the default state can be de-sugared by simply placing its transitions before the ordinary transitions, as follows:

```xml
<state name='S0'>
  <transition name='T3'> ... </transition>
  <transition name='T1'> ... </transition>
  <state name='S00'>
    <transition name='T2'> ... </transition>
  </state>
</state>
```

Our semantics, thus, omits to specify the default state, but simply assumes that default states are de-sugared in advance.


### Evaluation of guard conditions

```xml
<state name='S0'>
  <transition name='T1'> <guard condition='C1()' /> ... </transition>
  <transition name='T1'> <guard condition='C2()' /> ... </transition>
  <transition name='T1'> <guard condition='C3()' /> ... </transition>
</state>
```

Suppose the current state is `S0` and an event `T1` is occurred, where `C1()` is supposed to return false and `C2()` return true.
Will `C3()` be evaluated?
This matters when evaluation of the conditions has side effects.

_[Our semantics stops evaluating conditions once one is found.]_


### Names of nested states

Our semantics assumes that names of any states (regardless of being nested or not) should be unique under the scope of a FSM. An easy way to ensure this is to have a name for a nested state to have its parent state's name as the prefix. For example,

```xml
<state name='S0'>
  <state name='S0.0'>
    ...
  </state>
  ...
</state>
```