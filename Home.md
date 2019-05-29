# Contents
## Interfaces
### IMachine
State machine definition.
### IMachineEvent
Event that fire a transition.
### IState
A state of machine.
### ITransition
A transition that change machine from a state to another.
## Base classes
### Machine
A base implementation of a state machine.
### MachineEvent
A base event. This implementation provides a basic conversion from/to string to perform a simple use of basic events and give possible extend events with parameters.
### MachineState
Basic state to manage data in the life cicle.
### Transition
Basic transition.
