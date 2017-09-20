## React Component Approaches

### Four Ways to Create React Components

- es5 createClass
- **es6 class** (we'll use these for our stateful components)
- es5 stateless function
- **es6 stateless function** (we'll use these for our stateful components)
- there are many more..

### ES6 Class Component

- react es5 createclass autobound 'this' for you, react es6 class does not!
- PropTypes declared seperately
- Default props declared seperately
- Set initial state in contructor


**State and Stateless Component**
![State vs stateless component](note_images/image1471424153045.png)


#### Binding Issues

> ES5 Createclass Syntax

```javascript
// works just fine
<div onClick={this.handleClick}></div>
```

> ES6 Class Syntax

```javascript
// requires explicit bind with ES6 class
<div onClick={this.handleClick.bind(this)}></div>

// OR bind it in your class constructor
class Contacts extends React.Component {
  constructor(props) {
    super(props);
    this.handleClick = this.handleClick.bind(this);
  }
}
```

### Stateless Functional Components

```javascript
const HelloWorld = (props) => {
  return (
    <h1>Hello World</h1>
  );
};
```

**Benefits of Stateless Components**
- no class needed
- avoid this keyword
- enforced best practices (keep your presentational component pure)
- high signal-to-noise ratio
- enhanced code completion / intellisense
- bloated components are obvious
- easy to understand
- easy to test
- perfomance

**When to use stateless components**

*Class Component*:
- State 
- Reference to underlying DOM 
- Lifecyle Methods 
- Child functions (for performance)

*Stateless Components*:
- **everywhere else**

### Component Approaches - Containver vs Presentational Components

| Container | Presentation |
|:---|----|
| Little to no markup | Nearly all markup |
| Pass data and action down | Receive data and actions via props |
| Knows about Redux / Flux | Doesn't know about Redux / Flux |
| Often stateful | Typically functional stateless components |

## Prop Validation

- proptypes makes it possible to communicate that certain props are required
- proptyes will only be evaluated in dev mode, it's left out in production mode
- errors will be meaningful and precise

**Prop Validation**
![Prop Validation](note_images/image1471356939562.png)


## Demo Prop Validation

```javascript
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

// validation here
TextInput.propTypes = {
  name: PropTypes.string.isRequired,
  label: PropTypes.string.isRequired,
  onChange: PropTypes.func.isRequired,
  placeholder: PropTypes.string,
  value: PropTypes.string,
  error: PropTypes.string
};
```

## Extended Examples

> Extended Example Stateful Component / This is a container component

```javascript
import React, { PropTypes } from 'react';
import { connect } from 'react-redux';
import { bindActionCreators } from 'redux';
import * as courseActions from '../../actions/courseActions.js';
import CourseForm from './CourseForm.jsx';
import toastr from 'toastr';

class ManageCoursePage extends React.Component {

  constructor(props, context) {
    super(props, context);
    // init state here, it state is passed down via props, create new state
    this.state = {
      course: Object.assign({}, this.props.course),
      errors: {},
      saving: false
    };

    // bind your components functions
    this.updateCourseState = this.updateCourseState.bind(this);
    this.saveCourse = this.saveCourse.bind(this);
  }

  // 'hook' that react handles
  componentWillReceiveProps(nextProps) {
    // necessary to populate from when existing course is loaded directly
    if (this.props.course.id != nextProps.course.id) {
      this.setState({ course: Object.assign({}, nextProps.course)});
    }
  }

  // custom function
  updateCourseState(event) {
    const field = event.target.name;
    let course = this.state.course;
    course[field] = event.target.value;
    return this.setState({ course: course });
  }

  // custom function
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

  redirect() {
    this.setState({ saving: false });
    toastr.success('Course saved');
    this.context.router.push('/courses');
  }

  render() {
    return (
      <CourseForm 
        allAuthors={this.props.authors}
        onChange={this.updateCourseState}
        onSave={this.saveCourse}
        course={this.state.course}
        errors={this.state.errors}
        saving={this.state.saving}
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

// use context to access router directly 
ManageCoursePage.contextTypes = {
  router: PropTypes.object.isRequired
};

const getCourseById = (courses, id) => {
  const course = courses.filter(course => course.id == id);
  if (course) return course[0];
  return null;
};

// connects state to props, ownProps are the props of the component itself
const mapStateToProps = (state, ownProps) => {
  
  const courseId = ownProps.params.id; // from the path '/course/:id'
  let course = {id: '', watchHref:'', title: '', authorId: '', length: '', category: ''};

  if (courseId && state.courses.length > 0) course = getCourseById(state.courses, courseId);
  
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

// connects actions to component
const mapDispatchToProps = (dispatch) => {
  return {
    actions: bindActionCreators(courseActions, dispatch)
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(ManageCoursePage);
```

> Extended Example Stateless Component

```javascript
/*
This components get data via props.
You can clearly see that data / functions has been passed down via props.
*/
import React from 'react';
import TextInput from '../common/TextInput.jsx';
import SelectInput from '../common/SelectInput.jsx';

const CourseForm = ({ course, allAuthors, onSave, onChange, saving, errors }) => {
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

      {/* of course there will be more subcomponents here*/}

      <input type="submit"
        disabled={saving}
        value={saving ? 'Saving...' : 'Save'}
        className="btn btn-primary"
        onClick={onSave}
      />

    </form>
  );
};
// propType validation
CourseForm.propTypes = {
  course: React.PropTypes.object.isRequired,
  allAuthors: React.PropTypes.array,
  onSave: React.PropTypes.func.isRequired,
  onChange: React.PropTypes.func.isRequired,
  saving: React.PropTypes.bool,
  errors: React.PropTypes.object
};

export default CourseForm;
```