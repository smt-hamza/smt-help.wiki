## Put all things that need to be monitored in the future here.

- package 'history' has a fixed version in npm, this is due to incompatible version for applying baseUrl, try out newer versions in the future, newest version in 10/2016 (4.3.0) didnt work, currently using 2.1.2

- Not sure if your using react-router-redux but you may hit an issue if you upgrade to react-router 3
https://github.com/davezuko/react-redux-starter-kit/commit/0df26907

- package.json still contains raw reference to smt-glyphs and smt-sass use versionnrs. instead

- removing entities when editing an article threw errors, this was fixed by setting focusOffset manually to 1, we never remove mulitple entities at once, so this shouldn't be a problem although it is something to watch for the future

```JS
// in handleEntityChange, EditorPage component
const selectionState = new SelectionState({
  anchorKey: data.blockKey,
  anchorOffset: 0,
  focusKey: data.blockKey,
  focusOffset: 1,
});

// IMPORTANT NOTE: contentStateBefore.getBlockForKey(data.blockKey).getLength() instead of focusOffset: 1 throws errors.. while the prev mentioned fn returns 0.. 
```
