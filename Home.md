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

## Control Structure Blocks
All control structure commands such as `if`, `else`, `for`, and `while` must have their contents on a separate line. The reasoning behind this has to do with the addition of inner logic in the future. If one line of code is executed in a block, a one-liner control statement can seem sufficient, but once more than one line is potentially introduced in the future it must be moved beyond the one line anyways. To avoid refactoring in the future and to improve the consistency of the codebase, even one-liner control statements should be split into having the body on a separate line.

***

Correct:
```javascript
if (isTrue) {
    ...
} else {
    ...
}

for (let thing of things) {
    ...
}

while (isTrue) {
    ...
}
```

***

Incorrect:
```javascript
if (isTrue) {...}
else {...}

for (let thing of things) {...}

while (isTrue) {...}
```

## Bracing style
Due to an issue with the Javascript interpreter (as demonstrated on the following comment on this [Stack Overflow post](https://stackoverflow.com/questions/3218756/javascript-braces-on-new-line-or-not)), we will use K&R as demonstrated in previous code where the opening braces are on the same line as the control statement.
> The blunder he is referring to is how JavaScript handles the return statement differently in the following two scenarios:
```javascript
return {
   'status': 'ok'
};
```
> ... and:

```javascript
return 
{
   'status': 'ok'
};
```
> The first one will return an object with a status property, while the latter will return undefined because of semicolon insertion.