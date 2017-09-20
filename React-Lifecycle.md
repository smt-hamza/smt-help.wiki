## Props and State

Data for react components are held in two place **Props** & **State**.

**Props**: <br>
Look like HTML attributes, but immutable: this.props.username
Passed down and owned by parent.

**State**: <br>
Holds mutable state: this.state.username
Only use state on top level component.

_**Initial state**_
- getInitialState function: allows you to set initial state
- declare this in top level component (controller-view)

_**Default Prop Values**_
- getDefaultProps function: returns a set of values a component should use if the parent component doesnt pass them down


## Component Lifecycle (define them within your component)

### _componentWillMount_

**When**: <br>
Before initial render, both client and server

**Why**: <br>
Good spot to set initial state

---
### _componentDidMount_

**When**: <br>
After render

**Why**: <br>
Access DOM, integrate with frameworks, set timers, AJAX requests

---
### _componentWillReceiveProps_

**When**: <br>
When receiving new props. Not called on initial render.

**Why**: <br>
Set state before a render.

---
### _shouldComponentUpdate_

**When**: <br>
Before render when new props or state are being received.
Not called on initial render.

**Why**: <br>
Performance. Return false to void unnecessary re-renders.

---
### _componentWillUpdate_

**When**: <br>
Immediately before rendering when new props or state are being receibed.
Not called on initial render.

**Why**: <br>
Prepare for an update.

---
### _componentDidUpdate_

**When**: <br>
After component's update ar flushed to the DOM.
Not called for the inital render.

**Why**: <br>
Work with the DOM after an update.

---
### _componentWillUnmount_

**When**: <br>
Immediately before component is removed from the DOM

**Why**: <br>
Cleanup

## Keys for Dynamic Children

Add a key to dynamic child elements `<tr key={author.id}>`.
To render childcomponents dynamicly, you need to provide an unique key to any child component.
As components are added and removed, React uses the key to insure that child components are properly reordered or destroyed.