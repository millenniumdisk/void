`"Apple"` is a value.

Another value.

Passing a literal value as argument.
`console.log(52);`

Operators join different values to make one value. Values are smallest unit of information.

Store values in variables and use those variables.

Declare a variable.
`let firstName = "Dylan";`

Use a variable
`console.log(firstName);`

Variables can be used multiple times.
```jsx
console.log(firstName);
console.log(firstName);
console.log(firstName);
```

We can change the variable's value and it will change for all usage of the variable.
`let firstName = "Matilda";`

There are different naming conventions.

```jsx
let first = "jonas";
let firstNamePerson = "Matilda";
let first_name_person = "Roxy";
```

Illegal variable naming.
```jsx
let 3years = 3; //error because variable name starts with a number
let jonas&matilda = "JM"; // error because & is illegal in variable name
```

```jsx
// valid name
let jonas_matilda = "JM";
// variable names can only contain numbers, letters, underscores, or the dollar sign
// reserved javascript keywords are illegal to use in variable names
let new = 27; // error
//variable names can start with _ or $
// name is a reserved keyword but can be used but in some cases creates some problems
// write the start letter of a variable name in lowercase to follow convention
// all uppercase variable names are reserved for constants
let PI = 3.1415;
// use descriptive variable names

//good
let myFirstJob = "Programmer";
let myCurrentJob = "Teacher";
//bad
let job1 = "Programmer";
let job2 = "Teacher";
```