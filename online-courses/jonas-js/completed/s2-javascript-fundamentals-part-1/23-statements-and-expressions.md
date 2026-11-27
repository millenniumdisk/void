expression - a piece of code that produces a value

`3 + 4 // an expression`

a number is an expression too even though it is just a simple value because it will produce a value in javascript

`1991`

the same thing goes for something that will produce a boolean value

`true && false && ! false`

statement is like a bigger piece of code that is executed and will not produce a value by itself

it is like english

a declaration is like a complete sentence
and expressions are like the words that make up the sentences

we write our whole programs as a sequence of actions
these actions are statements

```jsx
if(23 > 10) { // doesn't produce a value since if is a statement
const str = "23 is bigger"; // string is an expression
}
```

in a template literal, we can only insert expressions, but not statements

```jsx
const me = "Jonas";
console.log("I'm ${2037 - 1991} years old ${me}"); // 2037 - 1991 is an expression and me is an expression
```