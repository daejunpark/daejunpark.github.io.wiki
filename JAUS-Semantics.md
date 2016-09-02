https://github.com/kframework/jaus-semantics

### Under-specified Behaviors

#### Entry/exit actions for nested states

Spec says (in p34):
> If a transition results in a nested state being entered, the entry and exit actions of the super-states are executed in the order of the nesting ...

but it is not clear what 'the order of the nesting' means.

Example:

```xml
<state name='S0'>
  <exit> <action name='ExS0' /> </exit>
  <state name='S00'>
    <exit> <action name='ExS00' /> </exit>
  </state>
</state>
<state name='S1'>
  <entry> <action name='EnS1' /> </entry>
  <state name='S10'>
    <entry> <action name='EnS10' /> </entry>
  </state>
</state>
```

Suppose we have a transition from `S00` to `S10`.
Which sequence of entry/exit actions will be executed?

1. `ExS00 ~> ExS0 ~> EnS1 ~> EnS10`
1. `ExS0 ~> ExS00 ~> EnS1 ~> EnS10`

_Our semantics took the first interpretation_.