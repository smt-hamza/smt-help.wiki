## Guidelines for Project Structure

**note: if there are concepts here that you don't understand, please check for documentation on the corresponding subject in the sidebar, I'm sure it's explained somewhere**

### Outside or **src** folder

- don't touch these files unless you know what you're doing
- let the project manager know about your changes
- gitignore them if their files only you need specifically

#### Tools

- holds our dev-server
- will hold cli app for generating files boilerplate -> todo

#### Typings

- Hold typings files for external packages
- makes our lives easier by supplying very thourough code intellisense, try vsCode editor to see it in action


### Inside our **src** folder

_basefiles in our src folder:_
- index.js
  - this is our application entry point
  - the initial calls to load data will happen here
- index.html
  - just a very plain html document
  - pulls in bundle.js containing **all** our js
- routes.jsx
  - we wont be using routes that much so this can remain in a single file in the root or our src
  - although it might seem that routing isn't needed, we'll still incorporate it since there are some ui changes that might need it 


#### actions/

- **actionTypes.js**: all the actions as contants
- other files:
  - these are actions ordered and named by concern
  - eg: authorActions.js

#### api/

- this is where our connection to the api lives
- **api calls must return a promise, and resolve / reject at completion**
- eg: authorApi.js

#### components/

- this is where our components live grouped in a folder except for our root component `App.jsx`
- **`App.jsx`**:
  - our main component: all other components are children of this component
- **common/**:
  - here we'll place all commonly shared components
  - eg: TextInput.jsx
- **component-group/**
  - contains all files for this component
  - eg: course/ contains -> CourseForm.jsx, CoursePage.jsx, ...

#### reducers/

- this folder holds our reducers as well as our rootreducer and initial component states
- **index.js**:
  - all the reducers will be combined in here, this is what the redux store pull in to create it's reducers
- initialState.js: a plain js object holding the init state of certain components
- other files:
  - every reducer as a seperate file / these files are closely linked to actions
  - eg: authorReducer.js

#### store/

- configueStore.js: a single file to configure our store, thats it!

#### styles/

- our eventual resting place for our styles
- will not contain styles until we are in the perfection stage
- still some research to be done on best approach / is it even necessary