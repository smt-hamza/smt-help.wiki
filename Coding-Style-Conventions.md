## ES6

We'll be using ES6 througout the app.

- no `vars` -> `let`
- `const` for functions and constants
- es6 destructuring: `{ course: course}` -> `{ course }`
- higher order functions on arrays `.map`, `.reduce`, `.filter`
- use arrow functions where ever possible

## Filenames

- Components
  - ComponentName.jsx:
  - the jsx extensions allows us to quickly identify whether jsx is used
  - adds code highlighting in most editors
  - allows us to have all the niceness like autocomplete and emmet
  - basicly everything in the components folder and router.jsx
  - first character uppercase
- everything else except root files
  - should have a descriptive name + type
  - reducer/imageReducer.js
  - actions/imageActions.js

## JS

- `{ 'leave space' }`
- enable eslint -> stick to linting recommendations
- single quotes, double quotes in html

### React

- single quotes in {}
- double quotes for props

> Component should look like this

```javascript
import React, { PropTypes } from 'react';
import CourseListRow from './CourseListRow';

const CourseList = ({ courses, someVar, someFunc }) => {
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
        {someVar && someFunc()} // do something if somevar is truthy, shortest way possible
      </tbody>
    </table>
  );
};

CourseList.propTypes = {
  courses: PropTypes.array.isRequired,
  someVar: PropTypes.bool,
  someFunc: PropTypes.func.isRequired,
};

export default CourseList;
```

## Commenting

- don't overdo it
- react is easily readable, only add comments to point to something special in particular, not to describe what we all already see, use the wiki if there's a lot to be explained
- use `//TODO:` as much as possible, we've all thought about something we should implement at a later stage but completely forgot, so please make your life and that of others easier by specifying what's still to come