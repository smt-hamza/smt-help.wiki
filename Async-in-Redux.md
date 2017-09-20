## Async in Redux

The main three packages for handing asynchronity in Redux are 'redux-thunk', 'redux-promise', 'redux-saga'.

**redux-thunk**:
- created by Redux creator Dan Abramov
- allows you the return functions instead of objects from you action creators
- easy to learn

**redux-promise**:
 - implements flux standard actions and promises
 - fairly new

**redux-saga**:
- uses ES6 generators
- impressive functionality
- easy to test
- hard to learn


### Redux Thunk

> Example deleteAuthor thunk

```javascript
export function delteAuthor(authorId) {
  return dispatch => {
    return AuthorApi.deleteAuthor(authorId).then(() => {
      dispatch(deletedAuthor(authorId));
    }).catch(handleError);
  };
}
```

Normally we return actions from our action-creator.
With 'redux-thunk' we can return functions instead, allowing us to call it later.

**Thunk** is a function that wraps an expression in order to delay it's evaluation.

### Restructuring to better seperate concerns


> src/components/course/CoursePage.js

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import * as courseActions from '../../actions/courseActions.js';
import { bindActionCreators } from 'redux';

class CoursesPage extends React.Component {

  constructor(props, context) {
    super(props, context);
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
      </div>
    );
  }

}

CoursesPage.propTypes = {
  actions: PropTypes.object.isRequired,
  courses: PropTypes.array.isRequired
};

const mapStateToProps = (state, ownProps) => ({ courses: state.courses });

const mapDispatchToProps = (dispatch) => { 
  return {
    actions: bindActionCreators(courseActions, dispatch)
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(CoursesPage);
```

### Add Thunk to Store

We'll need to update our store config.

> src/store/configureStore.js

```javascript
import thunk from 'redux-thunk';
//..
applyMiddleware(thunk, reduxImmutableStateInvariant())
//..
```

More middeware can be added in the same way. Check [redux middleware](http://link)

### Create Load Course Thunk

We'll create a way to load our courses when the initial app loads.

> src/actions/courseActions.js

```javascript
import * as types from './actionTypes';
import courseApi from '../api/mockCourseApi';

// exports action
export function loadCoursesSuccess(courses) {
  return { type: types.LOAD_COURSES_SUCCESS, courses };
}

// will get data, and dispatch an action with the data
export function loadCourse() {
  return function(dispatch) {// this wrapper function in important
    return courseApi.getAllCourses()
      .then(courses => dispatch(loadCoursesSuccess(courses)))
      .catch(error => { throw(error); });
  };
}
```

> src/actions/action.js

```javascript
export const LOAD_COURSES_SUCCESS = 'LOAD_COURSES_SUCCESS';
```


### Action Naming Convention

Add status to action type name.

### Load Courses in Reducer

> src/reducers/courseReducer.js

```javascript
import * as types from '../actions/actionTypes';

export default function courseReducer(state = [], action) {
  switch (action.type) {
    case types.LOAD_COURSES_SUCCESS:
      return action.courses;
    default:
      return state;
  }
}
```

### Dispatch Action on Page Load

> /src/index.js

```javascript
import { loadCourses } from './actions/courseActions';

const store = configureStore(/* good place to initialise store */);
store.dispatch(loadCourses());
```

### Create Course List Component

> touch src/components/course/CourseList.jsx

```javascript
import React, { PropTypes } from 'react';
import CourseListRow from './CourseListRow';

const CourseList = ({ courses }) => {
  return (
    <table className="table">
      <thead>
        <tr>
          <th>&nbsp</th>
          <th>Title</th>
          <th>Author</th>
          <th>Category</th>
          <th>Length</th>
        </tr>
      </thead>
      <tbody>
        {
          courses.map(course =>
            <CourseListRow key={course.id} course={course} />
          )
        }
      </tbody>
    </table>
  );
};

CourseList.propTypes = {
  courses: PropTypes.array.isRequired
};

export default CourseList;
```

> touch src/components/course/CourseListRow.jsx

```javascript
import React, { PropTypes } from 'react';
import { Link } from 'react-router';

const CourseListRow = ({ course }) => {
  return (
    <tr>
      <td><a href={course.watchHref} target="_blank">Watch</a></td>
      <td><Link to={'/course/' + course.id }>{course.title}</Link></td>
      <td>{course.authorId}</td>
      <td>{course.category}</td>
      <td>{course.length}</td>
    </tr>
  )
};

CourseListRow.propTypes = {
  course: PropTypes.object.isRequired
};

export default CourseListRow;
```

> src/components/course/CoursePage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import * as courseActions from '../../actions/courseActions.js';
import { bindActionCreators } from 'redux';
import CourseList from './CourseList.jsx';
import CourseListRow from './CourseListRow.jsx';

class CoursesPage extends React.Component {

  constructor(props, context) {
    super(props, context);
  }

  courseRow(course, index) {
    return (
      <div key={index}>{course.title}</div>
    );
  }

  render() {
    const { courses } = this.props;

    return (
      <div>
        <h1>Courses</h1>
        <CourseList courses={courses} />
      </div>
    );
  }

}

CoursesPage.propTypes = {
  actions: PropTypes.object.isRequired,
  courses: PropTypes.array.isRequired
};

const mapStateToProps = (state, ownProps) => ({ courses: state.courses });

const mapDispatchToProps = (dispatch) => { 
  return {
    actions: bindActionCreators(courseActions, dispatch)
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(CoursesPage);
```