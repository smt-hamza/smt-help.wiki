- create an action
- create a reducer
- add your reducer to the rootReducer
- add rootReducer to store (only once)
- instantiate store via provider (only once)
- connect with mapStateToProps and mapDispatchToProps
- that's it

## Actions

> src/actions/courseActions.js

```javascript
export function createCourse(course) {
  return { type: 'CREATE_COURSE', course };
}
```

## Reducer

- mkdir src/reducers
- touch src/reducers/courseReducer.js

> src/reducers/courseReducer.js

```javascript
export default function courseReducer(state = [], action) {
  switch (action.type) {
    case 'CREATE_COURSE':
      return [...state, Object.assign({}, action.course)];
    default:
      return state;
  }
}
```

## Root Reducer

- touch src/reducers/index.js

> src/reducers/index.js

```javascript
import { combineReducers } from 'redux';
import courses from './courseReducer.js';

const rootReducer = combineReducers({
  courses
});

export default rootReducer;
```

## Store

- mkdir src/store
- touch src/store/configureStore.js

> src/store/configureStore.js

```javascript
import { createStore, applyMiddleware } from 'redux';
import rootReducer from '../reducers';
import reduxImmutableStateInvariant from 'redux-immutable-state-invariant';

export default function configureStore(initialState) {
  return createStore(
    rootReducer, 
    initialState,
    applyMiddleware(reduxImmutableStateInvariant())
  );
}
```

**Checkout react slingshot for implementation details of hot reloading**

## Instantiate Store and Provider

> src/index.js

```javascript
import 'babel-polyfill';
import React from 'react';
import { render } from 'react-dom';
import { Router, browserHistory } from 'react-router';
import routes from './routes.jsx';
import './styles/styles.css';
import '../node_modules/bootstrap/dist/css/bootstrap.min.css';

import configureStore from './store/configureStore';
import { Provider } from 'react-redux';

const store = configureStore(/* good place to initialise store */);

render(
  <Provider store={store}>
    <Router history={browserHistory} routes={routes} />
  </Provider>,
  document.getElementById('app')
);
```


## Connect Container


> src/components/course/CoursesPage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import * as courseActions from '../../actions/courseActions.js';

class CoursesPage extends React.Component {

  constructor(props, context) {
    super(props, context);
    this.state = {
      course: { title: '' }
    };
    this.onTitleChange = this.onTitleChange.bind(this);
    this.onClickSave = this.onClickSave.bind(this);
  }

  onTitleChange(event) {
    const course = this.state.course;
    course.title = event.target.value;
    this.setState({ course: course });
  }

  onClickSave() {
    this.props.dispatch(courseActions.createCourse(this.state.course));
  }

  courseRow(course, index) {
    return (
      <div key={index}>{course.title}</div>
    );
  }

  render() {
    return (
      <div>
        <h1>Courses</h1>
        {this.props.courses.map(this.courseRow)}
        <input 
          type="text"
          onChange={this.onTitleChange}
          value={this.state.course.title}
        />
        <input
          type="submit"
          value="save"
          onClick={this.onClickSave}
        />
      </div>
    );
  }

}

CoursesPage.propTypes = {
  dispatch: PropTypes.func.isRequired,
  courses: PropTypes.array.isRequired
};

const mapStateToProps = (state, ownProps) => ({ courses: state.courses });

const mapDispatchToProps = () => ({});

export default connect(mapStateToProps)(CoursesPage);
```