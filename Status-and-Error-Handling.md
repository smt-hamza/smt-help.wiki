## Create Preloader Component

- app shows blank page when api calls are made we're going to fix this with a preloader component

> touch src/components/common/LoadingDots.jsx

```javascript
import React, { PropTypes } from 'react';

class LoadingDots extends React.Component {
  constructor(props, context) {
    super(props, context);

    this.state = { frame: 1 };
  }

  componentDidMount() {
    this.interval = setInterval(() => {
      this.setState({ // eslint-disable-line react/no-did-unmount-set-state
        frame: this.state.frame + 1
      });
    }, this.props.interval);
  }

  componentWillUnmount() {
    clearInterval(this.interval);
  }

  render () {
    let dots = this.state.frame % (this.props.dots + 1);
    let text = '';
    while (dots > 0) {
      text += '.';
      dots--;
    }
    return <span {...this.props}>{text}&nbsp;</span>;
  }
}

LoadingDots.defaultProps = {
  interval: 300, dots: 3
};

LoadingDots.propTypes = {
  interval: PropTypes.number,
  dots: PropTypes.number
};

export default LoadingDots;
```

We'll add this to our header.

> src/components/common/Header.jsx

```javascript
import React, {PropTypes} from 'react';
import { Link, IndexLink } from 'react-router';
import LoadingDots from './LoadingDots.jsx';

const Header = () => {
  return (
    <nav>
      <IndexLink to="/" activeClassName="active">Home</IndexLink>
      {" | "}
      <Link to="/about" activeClassName="active">About</Link>
      {" | "}
      <Link to="/courses" activeClassName="active">Courses</Link>
      <LoadingDots interval={100} dots={20}></LoadingDots>
    </nav>
  );
};

export default Header;
```

## Create AJAX Status Actions

- we'll create an action to check how many ajax calls are running
- add new type to actionTypes
- add initialState

> src/actions/actionTypes.js

```javascript
//..
export const BEGIN_AJAX_CALL = 'BEGIN_AJAX_CALL';
```

> src/reducers/initialState.js

```javascript
export default {
  authors: [],
  courses: [],
  ajaxCallsInProgress: 0
};
```

> touch src/actions/ajaxStatusActions.js

```javascript
import * as types from './actionTypes';

export function beginAjaxCall() {
  return { type: types.BEGIN_AJAX_CALL };
}
```

## Create AJAX Status Reducer

- create ajaxStatusReducer
- add reducer to rootReducer
- add initialState
> src/reducers/initialState.js

```javascript
export default {
  authors: [],
  courses: [],
  ajaxCallsInProgress: 0
};
```

> touch src/reducers/ajaxStatusReducer.js

```javascript
import * as types from '../actions/actionTypes.js';
import initialState from './initialState';

const actionTypeEndsInSuccess = (type) => {
  return type.substring(type.length - 8) == '_SUCCESS';
};

const ajaxStatusReducer = (state = initialState.ajaxCallsInProgress, action) => {
  if (action.type == types.BEGIN_AJAX_CALL) {
    return state + 1;
  } else if (actionTypeEndsInSuccess(action.type)) {
    return state -1;
  }
  
  return state;
};

export default ajaxStatusReducer;
```

> src/reducers/index.js

```javascript
import { combineReducers } from 'redux';
import courses from './courseReducer';
import authors from './authorReducer';
import ajaxCallsInProgress from './ajaxStatusReducer';

const rootReducer = combineReducers({
  courses, authors, ajaxCallsInProgress
});

export default rootReducer;
```

> src/reducers/initialState.js

```javascript
export default {
  authors: [],
  courses: [],
  ajaxCallsInProgress: 0
};
```

> src/actions/actionTypes.js

```javascript
//..
export const BEGIN_AJAX_CALL = 'BEGIN_AJAX_CALL';
```


## Call Begin AJAX in Thunks

- we'll dispatch these actions from our thunks

> src/actions/authorActions.js & src/actions/courseActions.js

```javascript
// in out thunk add the dispatch to as the first line within the frist return
export function someThunk() {
  return function(dispatch) {// this wrapper function in important
    dispatch(beginAjaxCall());
    return //..
  };
}
```

## Hide Preloader Based on Status

- to only show the loading animation when needed we'll have to add redux to our App container since this houses the header
- we'll pass down a loading prop
- header component will read this prop and dispay loading animation accordingly


> src/components/App.jsx

```javascript
import React, {PropTypes} from 'react';
import Header from './common/Header.jsx';
import { connect } from 'react-redux';

class App extends React.Component {
  render() {
    return (
      <div className="container-fluid">
        <Header 
          loading={this.props.loading}
        />
        {this.props.children}
      </div>
    );
  }
}

App.propTypes = {
  children: PropTypes.object.isRequired,
  loading: PropTypes.bool.isRequired
};

const mapStateToProps = (state, ownProps) => {
  return {
    loading: state.ajaxCallsInProgress > 0
  };
};

export default connect(mapStateToProps)(App);
```

> src/components/common/Header.jsx

```javascript
import React, {PropTypes} from 'react';
import { Link, IndexLink } from 'react-router';
import LoadingDots from './LoadingDots.jsx';

const Header = ({ loading }) => {
  return (
    <nav>
      <IndexLink to="/" activeClassName="active">Home</IndexLink>
      {" | "}
      <Link to="/about" activeClassName="active">About</Link>
      {" | "}
      <Link to="/courses" activeClassName="active">Courses</Link>
      {loading && <LoadingDots interval={100} dots={20} />}
    </nav>
  );
};

Header.propTypes = {
  loading: PropTypes.bool.isRequired
};

export default Header;
```

## Use Promises to Wait for Thunks

- we'll add functionality to show the courses page only when the api call is finished
- this is easily done sice our thunk returns a promise

> src/components/course/ManageCoursePage.jsx

```javascript
//.. in class
  saveCourse(event) {
    event.preventDefault();
    this.props.actions.saveCourse(this.state.course)
      .then(() => this.redirect());
    
  }

  redirect() {
    this.context.router.push('/courses');
  }
//..
```

## Create Form Submission Loading Indicator

- we'll show some ui updates to confirm to the user that the form has been submitted

> src/components/course/ManageCoursePage.jsx

```javascript
//..
class ManageCoursePage extends React.Component {

  constructor(props, context) {
    super(props, context);
    this.state = {
      //..
      saving: false
    };

    this.updateCourseState = this.updateCourseState.bind(this);
    this.saveCourse = this.saveCourse.bind(this);
  }

  saveCourse(event) {
    event.preventDefault();
    this.setState({ saving: true });
    this.props.actions.saveCourse(this.state.course)
      .then(() => this.redirect());
  }

  redirect() {
    this.setState({ saving: false });
    this.context.router.push('/courses');
  }

  render() {
    return (
      <CourseForm 
        {/* .. */}
        saving={this.state.saving}
      />
    );
  }
}
//..
```

> src/components/course/ManageCoursePage.jsx

```javascript
import React from 'react';
import TextInput from '../common/TextInput.jsx';
import SelectInput from '../common/SelectInput.jsx';

const CourseForm = ({ course, allAuthors, onSave, onChange, saving, errors }) => {
  return (
    <form>
      {/* ... */}
      <input type="submit"
        disabled={saving}
        value={saving ? 'Saving...' : 'Save'}
        className="btn btn-primary"
        onClick={onSave}
      />
    </form>
  );
};

CourseForm.propTypes = {
  //..
  saving: React.PropTypes.bool,
  //..
};

export default CourseForm;
```

## Display Save Notification

- we'll use an external library toastr for this
- import it's css
- import the js in MCP

> src/components/course/ManageCoursePage.jsx

```javascript
import toastr from 'toastr';
//..
  redirect() {
    this.setState({ saving: false });
    toastr.success('Course saved');
    this.context.router.push('/courses');
  }
//..
```

## Error Handling

- api will reject request if courtle title is smaller than 1 character
- you can see unhandled promise rejection in chrome dev console
- we could do this in courseActions or ManageCoursePage

> src/components/course/ManageCoursePage.jsx

```javascript
//..
  saveCourse(event) {
    event.preventDefault();
    this.setState({ saving: true });
    this.props.actions.saveCourse(this.state.course)
      .then(() => this.redirect())
      .catch(error => {
        toastr.error(error);
        this.setState({ saving: false });
      });
  }
//..
```

> src/actions/actionTypes.ks

```javascript
//..
export const AJAX_CALL_ERROR = 'AJAX_CALL_ERROR';
```

> src/actions/ajaxStatusActions.js

```javascript
//..
export function ajaxCallError() {
  return { type: types.AJAX_CALL_ERROR };
}
```

> src/reducers/ajaxStatusReducer.js

```javascript
import * as types from '../actions/actionTypes.js';
import initialState from './initialState';

const actionTypeEndsInSuccess = (type) => {
  return type.substring(type.length - 8) == '_SUCCESS';
};

const ajaxStatusReducer = (state = initialState.ajaxCallsInProgress, action) => {

  if (action.type == types.BEGIN_AJAX_CALL) {
    return state + 1;
  } else if (action.type == types.AJAX_CALL_ERROR || actionTypeEndsInSuccess(action.type)) {
    return state -1;
  }

  return state;
};

export default ajaxStatusReducer;
```


> src/actions/courseActions.js

```javascript
//..
import { ajaxCallError } from './ajaxStatusActions';
//..
export function saveCourse(course) {
  return function (dispatch, getState) { // zith getState you can access redux store directly
    dispatch(beginAjaxCall());
    return courseApi.saveCourse(course)
      .then(course => {
        course.id ? 
          dispatch(updateCourseSuccess(course)) : 
          dispatch(createCourseSuccess(course));
      })
      .catch(error => { 
        dispatch(ajaxCallError(error));
        throw(error);
      });
  };
}
```