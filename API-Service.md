- basicly anything that returns a promise is ok, we expect a promise because our app uses redux-thunk which handles the async calls

> Example AuthorApi

```javascript
class AuthorApi {
  static getAllAuthors() {
    return new Promise((resolve, reject) => {
      // code here
    });
  }
}

export default AuthorApi;
```