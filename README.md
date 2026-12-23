# JavaScript Study Notes

My notes and practice code from learning JavaScript. Each file covers one topic, with short examples and comments that explain what the code does.

## Topics

### Basics

| File | What it covers |
|---|---|
| [`Variables.js`](Variables.js) | `let`, `const`, block scope and `typeof` |
| [`Operators.js`](Operators.js) | Arithmetic, assignment and comparison operators |
| [`Strings.js`](Strings.js) | String length, quotes and escape characters |
| [`Conditional.js`](Conditional.js) | `if`/`else`, nested `if`, ternary and `switch` |
| [`Loops.js`](Loops.js) | `for` and `while` loops |
| [`Dates.js`](Dates.js) | Creating dates and reading their parts |

### Functions and data

| File | What it covers |
|---|---|
| [`Functions.js`](Functions.js) | Arrow functions, hoisting, self-invoking functions, default parameters, `call`, `apply` and `bind` |
| [`Arrays.js`](Arrays.js) | Creating arrays, `push`, `pop`, `shift` and `unshift` |
| [`Objects.js`](Objects.js) | Object literals, properties and methods |
| [`Classes.js`](Classes.js) | Constructors, inheritance, getters and setters |
| [`RegularExpression.js`](RegularExpression.js) | `match`, `search`, `replace` and flags |
| [`Exceptions.js`](Exceptions.js) | `try`/`catch`, `throw` and error types |

### Browser and server

| Folder | What it covers |
|---|---|
| [`HTML DOM`](HTML%20DOM) | A practice page for selecting elements, changing styles, reading form input and handling events |
| [`nodejs`](nodejs) | A small web server made with Node's `http` module |

`Events.js`, `Math.js` and `Numbers.js` are empty for now.

## Getting started

You need [Node.js](https://nodejs.org/) to run the scripts.

```bash
git clone https://github.com/Ayano18/JavaScript.git
cd JavaScript
node Exceptions.js
```

Output:

```text
An error occurred: calling is not defined

Number: Even Number

Application Error: User must be 18 or older.

error: referencecall is not defined
```

To run another topic, replace `Exceptions.js` with its file name.

- **`Operators.js`:** the function calls are commented out. Remove the `//` before `Arithmetic();`, `Assignment();` or `Comparisons();` to see the output.
- **DOM page:** open `HTML DOM/index.html` in your browser.
- **Web server:** run `node nodejs/try.js`, then visit <http://localhost:8080>. Press `Ctrl + C` to stop it.

## Author

[Ayano18](https://github.com/Ayano18)
