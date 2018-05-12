# Style Guidelines
## Variable Usage and Naming
Due to consistency among other common programming languages, ES6's `let` should be used in place of `var` in all cases, unless completely avoidable. MDN's pages demonstrate the slight difference between their uses in these articles: [var](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var) and [let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let).

Variables should not have single character names unless it is the most appropriate for the situation. For example, an x coordinate can be named `x`, for that is the simplest appropriate name.

Lists should have plural names of the singular kind of data held in it.
```javascript
let things = [thing1, thing2, thing3];
```

In regards to looping, the current variable of the iteration should be the singular form of the plural collection name.
```javascript
for (let thing of things) {
    ...
}
```