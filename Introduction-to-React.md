## React Core Concepts

React is just a way of creating components.  <br>
**What sets it apart is its light weight and pluggable nature**

**Why React?**
- Fast: can scale to large apps, uses virtual dom behind the scenes
- Composable: nest components into components with ease, pass data down with props
- Pluggable: easily integrate it with other technologies
- Isomorphic Friendly: doesnt need the dom to render, same code on front-end and backend
- Simple to learn: simple api
- Battle Proven

**Companies heavily relying on React**
- facebook
- instagram
- flipboard
- BBC
- adobe
- yahoo
- dropbox
- paypal
- new york times
- reddit
- airbnb
- pintrest
- ...

### React and MVC

React is the view layer and often also the controller layer in MVC.


### Two-way Binding Risks

- Unpredictable behavior
- Cascading updates
- Tricky debugging

**One way dataflow is easy to comprehend and debug**

### JSX

- 'HTML' in JS
- Differences: className instead of class and htmlFor instead of for
- Compiles to JS (like a preprocessing language)
- Optional

> **JSX to HTML**

```js
<h1 color="red">Top Dog</h1>

// compiles to

React.createElement("h1", {color: "red"}, "Heading here")
```

**Comparison**

![Comparison](note_images/image1471342675386.png)

### HTML in JS A Justification

**What about seperation of concerns?** <br>
If you look at front end frameworks like Angular, Ember or Knockout, they effectively put JS in HTML.
React does the opposite.

**JS in HTML Looping Logic** <br>
Angular: `<div ng-repeat="user in users">` <br>
Ember: `{{ #each user in users }}` <br>
Knockout: `data-bind="foreach:users"`

**You have to learn this proprietary way of putting JS logic in HTMl which is then parsed by the responding front-end framework.**

**React puts HTML in JS** <br>
`{users.map(createUserRow)}`

This approach should appeal more to developers because JS is much more powerful than hmtl could ever be.
So instead of putting our logic in HTML we put the HTML in our JS giving us finegrained control over our application.

**The important thing to take away here: HTML and JS have always been closely linked. They must be carefully kept in sync.** <br>
Keeping HTML and JS in sync is tricky. Often these get out of sync and our application breaks and becomes hard to debug. <br>
A typo in the markup could break our app without any help from our debugger, they silently fail in other frameworks. <br>
**JSX tells you what line your HTML breaks!** <br>
**JSX honors the approach of fail fast and fail loudly.** <br>
**Integrating intertwined concerns aids debugging.**

### JSX Editors

- sublime
- brackets
- webstorm (any intelliJ deriavative)
- atom
- visual studio (code) _**i highly recommend this editor**_

### Virtual DOM

Virtual DOM is an abstraction on top of the DOM that handles DOM manipulations for us. <br>
Virtual DOM allows us to change the DOM only on places where the DOM needs to be updated. <br>
Updating the dom is slow. Virtual dom allows us to be efficienct without putting more thought to it. <br>
 <br>
**Why Virtual DOM**

| Without Virtual DOM | With Virtual DOM |
|:---|:----|
| Blindly update DOM using new state | Compare DOM's current state tot desired new state |
| x | Update the DOM in the most efficient way |
 <br>
**When your app state changes the DOM changes, this happens in memory, so it's fast**
 <br>
**Performance can go even faster**
- shouldComponentUpdate allows us to define whether a component should change on update
- PureRenderMixin + immutability, makes react faster because it can do reference comparisons
 <br>
**Synthetic Events**
- abstracts away browser events and mitigates browser specific event quirks
 <br>
**Isomorphic Support**
- render on the server

## React Composition

### Controller Views

React makes it trivial to compose react components together.

![ChangeMyName](note_images/image1471355532559.png)

In the example above:
- Avatar is composed of two other components, profilepic and profilelink
- Avatar compnonent own profilepic and profilelink components (setting the props)
 
**Controller / Container Views**
- A controller view is simply a React top level component. 
- It's sets data for child components via props.
- Interacts with stores
*not recommended to nest controller-views*