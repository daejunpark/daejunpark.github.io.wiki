https://github.com/kframework/jaus-semantics

### Under-specified Behaviors

#### Entry/exit actions for nested states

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




#### Entry/exit actions for nested states (more complicated)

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
