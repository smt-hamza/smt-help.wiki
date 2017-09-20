### Create Manage Course Page

To add editing and adding courses functionality we'll make an ManageCourse component, this will be our container component.

> touch src/components/course/ManageCoursePage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import { bindActionCreators } from 'redux';
import * as courseActions from '../../actions/courseActions.js'


class ManageCoursesPage extends React.Component {

  constructor(props, context) {
    super(props, context);
  }

  render() {
    return (
      <h1>test</h1>
    );
  }

}

ManageCoursesPage.propTypes = {
  actions: PropTypes.object.isRequired
};

const mapStateToProps = (state, ownProps) => ({ state: state });

const mapDispatchToProps = (dispatch) => {
  return {
    actions: bindActionCreators(courseActions, dispatch)
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(ManageCoursesPage);
```


> src/routes.jsx

```javascript
import React from 'react';
import { Route, IndexRoute } from 'react-router';
import App from './components/App.jsx';
import HomePage from './components/home/HomePage.jsx';
import AboutPage from './components/about/AboutPage.jsx';
import CoursesPage from './components/course/CoursesPage.jsx';
import ManageCoursePage from './components/course/ManageCoursePage.jsx';

export default (
  <Route path="/" component={App}>
    <IndexRoute component={HomePage} />
    <Route path="about" component={AboutPage} />
    <Route path="courses" component={CoursesPage} />
    <Route path="course" component={ManageCoursePage} />
    <Route path="course/:id" component={ManageCoursePage} />
  </Route>
);
```

### Create Manage Course Form

> touch src/components/course/CourseForm.jsx

```javascript
import React from 'react';
import TextInput from '../common/TextInput.jsx';
import SelectInput from '../common/SelectInput.jsx';

const CourseForm = ({ course, allAuthors, onSave, onChange, loading, errors }) => {
  return (
    <form>
      <h1>Manage Course</h1>
      
      <TextInput
        name="title"
        label="Title"
        value={course.title}
        onChange={onChange}
        error={errors.title} 
        />

      <SelectInput
        name="authorId"
        label="Author"
        value={course.authorId}
        defaultOption="Select Author"
        options={allAuthors}
        onChange={onChange}
        error={errors.authorId}
        />

      <TextInput
        name="category"
        label="Category"
        value={course.category}
        onChange={onChange}
        error={errors.category}
        />

      <TextInput
        name="length"
        label="Length"
        value={course.length}
        onChange={onChange}
        error={errors.length}
        />

      <input type="submit"
        disabled={loading}
        value={loading ? 'Saving...' : 'Save'}
        className="btn btn-primary"
        onClick={onSave}
      />

    </form>
  );
};

CourseForm.propTypes = {
  course: React.PropTypes.object.isRequired,
  allAuthors: React.PropTypes.array,
  onSave: React.PropTypes.func.isRequired,
  onChange: React.PropTypes.func.isRequired,
  loading: React.PropTypes.bool,
  errors: React.PropTypes.object
};

export default CourseForm;
```


### Create Form Input Components

> touch src/components/common/TextInput.jsx

```javascript
import React, { PropTypes } from 'react';

const TextInput = ({ name, label, onChange, placeholder, value, error }) => {
  let wrapperClass = 'form-group';

  if (error && error.length > 0) {
    wrapperClass += ' has-error';
  }

  return (
    <div className={wrapperClass}>
      <label htmlFor="{name}">{label}</label>
      <div className="field">
        <input 
          type="text"
          name={name}
          className="form-control"
          placeholder={placeholder}
          value={value}
          onChange={onChange}
          />
        {error && <div className="alert alert-danger">error</div>}
      </div>
    </div>
  );
};

TextInput.propTypes = {
  name: PropTypes.string.isRequired,
  label: PropTypes.string.isRequired,
  onChange: PropTypes.func.isRequired,
  placeholder: PropTypes.string,
  value: PropTypes.string,
  error: PropTypes.string
};

export default TextInput;
```

> touch src/components/common/SelectInput.jsx

```javascript
import React, { PropTypes } from 'react';

const SelectInput = ({ name, label, onChange, defaultOption, value, error, options }) => {
  return (
    <div className="form-group">
      <label htmlFor="{name}">{label}</label>
      <div className="field">
        <select 
          type="text"
          name={name}
          value={value}
          className="form-control"
          onChange={onChange}
          >
          <option value="">{defaultOption}</option>
          {options.map((option) => (
            <option key={option.value} value={option.value}>{option.text}</option>
          ))}
        </select>
        {error && <div className="alert alert-danger">error</div>}
      </div>
    </div>
  );
};

SelectInput.propTypes = {
  name: PropTypes.string.isRequired,
  label: PropTypes.string.isRequired,
  onChange: PropTypes.func.isRequired,
  defaultOption: PropTypes.string,
  value: PropTypes.string,
  error: PropTypes.string,
  options: PropTypes.arrayOf(PropTypes.object)
};

export default SelectInput;
```


### Manage Course Form

> src/components/course/ManageCoursePage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import { bindActionCreators } from 'redux';
import * as courseActions from '../../actions/courseActions.js';
import CourseForm from './CourseForm.jsx';

class ManageCoursePage extends React.Component {

  constructor(props, context) {
    super(props, context);
    this.state = {
      course: Object.assign({}, this.props.course),
      errors: {}
    };
  }

  render() {
    return (
      <CourseForm 
        allAuthors={[]}
        course={this.state.course}
        errors={this.state.errors}
      />
    );
  }

}

ManageCoursePage.propTypes = {
  course: PropTypes.object.isRequired,
  errors: PropTypes.object
};

const mapStateToProps = (state, ownProps) => {
  let course = {id: '', watchHref:'', title: '', authorId: '', length: '', category: ''};
  return { course: course };
};

const mapDispatchToProps = (dispatch) => {
  return {
    actions: bindActionCreators(courseActions, dispatch)
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(ManageCoursePage);
```

### Create Author Actions

> touch src/actions/authorActions.js

```javascript
import AuthorApi from '../api/mockAuthorApi';
import * as types from './actionTypes';

export function loadAuthorsSuccess(authors) {
  return { type: types.LOAD_AUTHORS_SUCCESS, authors };
}

export function loadAuthors() {
  return dispatch => {
    return AuthorApi.getAllAuthors()
      .then(authors => { dispatch(loadAuthorsSuccess(authors)); })
      .catch(error => { throw(error); });
  };
}
```

> src/actions/actionTypes.js

```javascript
export const LOAD_COURSES_SUCCESS = 'LOAD_COURSES_SUCCESS';
export const LOAD_AUTHORS_SUCCESS = 'LOAD_AUTHORS_SUCCESS';
```

### Create Author Reducer

- almost same as courseReducer
- since we are initializin state in multiple places we want to extract them to a seperate file so we can have an overview of the objects held in our store.
- we'll add loadAuthors to our app loadtime
- we'll add authors to rootreducer

> touch src/reducers/initialState.js

```javascript
export default {
  authors: [],
  courses: []
};
```

> touch src/reducers/authorReducer.js

```javascript
import * as types from '../actions/actionTypes';
import initialState from './initialState';

export default function authorReducer(state = initialState.authors, action) {
  switch (action.type) {
    case types.LOAD_AUTHORS_SUCCESS:
      return action.authors;
    default:
      return state;
  }
}
```
> touch src/reducers/coursesReducer.js

```javascript
import * as types from '../actions/actionTypes';
import initialState from './initialState';

export default function courseReducer(state = initialState.courses, action) {
  switch (action.type) {
    case types.LOAD_COURSES_SUCCESS:
      return action.courses;
    default:
      return state;
  }
}
```

> src/index.js

```javascript
import 'babel-polyfill';
import React from 'react';
import { render } from 'react-dom';
import { Router, browserHistory } from 'react-router';
import routes from './routes.jsx';
import './styles/styles.css';
import '../node_modules/bootstrap/dist/css/bootstrap.min.css';
import { loadCourses } from './actions/courseActions';
import { loadAuthors } from './actions/authorActions';

import configureStore from './store/configureStore';
import { Provider } from 'react-redux';

const store = configureStore(/* good place to initialise store */);
store.dispatch(loadCourses());
store.dispatch(loadAuthors());

render(
  <Provider store={store}>
    <Router history={browserHistory} routes={routes} />
  </Provider>,
  document.getElementById('app')
);
```

### Map Author Data for Dropdown

- we need to translate the shape of the data, we'll do this in mapStateToProps

> src/components/course/ManageCoursePage

```javascript
//..
  render() {
    return (
      <CourseForm 
        allAuthors={this.props.authors}
        course={this.state.course}
        errors={this.state.errors}
      />
    );
  }
//..
const mapStateToProps = (state, ownProps) => {
  let course = {id: '', watchHref:'', title: '', authorId: '', length: '', category: ''};

  const authorsFormattedForDropdown = state.authors.map(author => {
    return {
      value: author.id,
      text: author.firstName + ' ' + author.lastName
    };
  });
  
  return { 
    course: course,
    authors: authorsFormattedForDropdown
  };
};
//..
```

> src/reducers/index.js

```javascript
import { combineReducers } from 'redux';
import courses from './courseReducer';
import authors from './authorReducer';

const rootReducer = combineReducers({
  courses, authors
});

export default rootReducer;
```

### Create Form Change Handler

- we'll need add a change handler to in the input components, they are managed components so typing in them wont work
- we'll add the new constatns to the constants file

> src/components/course/ManageCoursePage.jsx

```javascript
//..
  updateCourseState(event) {
    const field = event.target.name;
    let course = this.state.course;
    course[field] = event.target.value;
    return this.setState({ course: course });
  }

  render() {
    return (
      <CourseForm 
        allAuthors={this.props.authors}
        onChange={this.updateCourseState}
        course={this.state.course}
        errors={this.state.errors}
      />
    );
  }
}
//..
```

### Create Save Course Thunk

- our form need a save action

> src/actions/courseActions.js

```javascript
//..
export function updateCourseSuccess(course) {
  return { type: types.UPDATE_COURSES_SUCCESS, course };
}

export function createCourseSuccess(course) {
  return { type: types.CREATE_COURSES_SUCCESS, course };
}
//..
export function saveCourse(course) {
  return function (dispatch, getState) { // zith getState you can access redux store directly
    return courseApi.saveCourse(course)
      .then(course => {
        course.id ? // course.id will not exist when creating new course
          dispatch(updateCourseSuccess(course)) : 
          dispatch(createCourseSuccess(course));
      })
      .catch(error => { throw(error); });
  };
}
//..
```

> src/actions/actionTypes.js

```javascript
export const LOAD_COURSES_SUCCESS = 'LOAD_COURSES_SUCCESS';
export const LOAD_AUTHORS_SUCCESS = 'LOAD_AUTHORS_SUCCESS';
export const UPDATE_COURSE_SUCCESS = 'UPDATE_COURSE_SUCCESS';
export const CREATE_COURSE_SUCCESS = 'CREATE_COURSE_SUCCESS';
```

### Handle Creates and Updates in Reducer

- we'll add the corresponding reducers

> src/reducers/courseReducer.js

```javascript
// keep the immutability
case types.CREATE_COURSE_SUCCESS:
      return [...state, Object.assign({}, action.course)];

// filter out the course to update then add the update value
case types.UPDATE_COURSE_SUCCESS:
  return [
    ...state.filter(course => course.id !== action.course.id),
    Object.assign({}, action.course)
  ];
```

### Dispatch Create and Update

- lets create a savecourse fn in ManageCoursePage
- we will simply dispatch the action that we just created
- we will add a add course btn

> src/components/course/ManageCoursePage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import { bindActionCreators } from 'redux';
import * as courseActions from '../../actions/courseActions.js';
import CourseForm from './CourseForm.jsx';

class ManageCoursePage extends React.Component {

  constructor(props, context) {
    super(props, context);
    this.state = {
      course: Object.assign({}, this.props.course),
      errors: {}
    };

    this.updateCourseState = this.updateCourseState.bind(this);
    this.saveCourse = this.saveCourse.bind(this);
  }

  updateCourseState(event) {
    const field = event.target.name;
    let course = this.state.course;
    course[field] = event.target.value;
    return this.setState({ course: course });
  }

  saveCourse(event) {
    event.preventDefault();
    this.props.actions.saveCourse(this.state.course);
  }

  render() {
    return (
      <CourseForm 
        allAuthors={this.props.authors}
        onChange={this.updateCourseState}
        onSave={this.saveCourse} // here
        course={this.state.course}
        errors={this.state.errors}
      />
    );
  }
}

ManageCoursePage.propTypes = {
  course: PropTypes.object.isRequired,
  errors: PropTypes.object,
  authors: PropTypes.array.isRequired,
  actions: PropTypes.object.isRequired
};

//..
```

> src/components/course/CoursePage.jsx

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import * as courseActions from '../../actions/courseActions.js';
import { bindActionCreators } from 'redux';
import CourseList from './CourseList.jsx';
import { browserHistory } from 'react-router';

class CoursesPage extends React.Component {

  constructor(props, context) {
    super(props, context);
    this.redirectToAddCoursePage = this.redirectToAddCoursePage.bind(this);
  }

  courseRow(course, index) {
    return (
      <div key={index}>{course.title}</div>
    );
  }

  redirectToAddCoursePage() {
    browserHistory.push('/course');
  }

  render() {
    const { courses } = this.props;

    return (
      <div>
        <h1>Courses</h1>
        <input type="submit"
          value="Add Course"
          className="btn btn-primary"
          onClick={this.redirectToAddCoursePage}
        />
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
### Redirect via React Router Context

Context allows us to access the router directly. Don't use context unless you have done the research! It's only best practice is some cases like this.

> src/components/course/ManageCoursePage.jsx

```javascript
//..
  saveCourse(event) {
    event.preventDefault();
    this.props.actions.saveCourse(this.state.course);
    this.context.router.push('/courses');
  }
//..
// pulls in the router so we can use it
ManageCoursePage.contextTypes = {
  router: PropTypes.context.isRequired
};
//..
```

### Populate Form via mapStateToProps

- the form needs to be populated when someone clicks the course
- we'll add the data via mapStateToProps in ManageCoursePage
- ownProps allows us to access the props of our component
- we'll need to add a way of initializing our data when the route is hit directly

> src/components/course/ManageCoursePage.jsx

```javascript
//..
const getCourseById = (courses, id) => {
  const course = courses.filter(course => course.id == id);
  if (course) return course[0];
  return null;
};

const mapStateToProps = (state, ownProps) => {
  
  const courseId = ownProps.params.id; // from the path '/course/:id'

  let course = {id: '', watchHref:'', title: '', authorId: '', length: '', category: ''};

  if (courseId) {
    course = getCourseById(state.courses, courseId);
  }

  const authorsFormattedForDropdown = state.authors.map(author => {
    return {
      value: author.id,
      text: author.firstName + ' ' + author.lastName
    };
  });
  
  return { 
    course: course,
    authors: authorsFormattedForDropdown
  };
};
//..
```

### Update State via componentWillReceiveProps

- componentWillReceiveProps updates our state when props change

> 

```javascript
//.. in class
  componentWillReceiveProps(nextProps) {
    // necessary to populate from when existing course is loaded directly
    if (this.props.course.id != nextProps.course.id) {
      this.setState({ course: Object.assign({}, nextProps.course)});
    }
  }
//..
```
