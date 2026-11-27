# 01-high-level-overview-of-js

high level

resources is not needed to be managed because of abstraction but the language becomes slow because it is not optimized

garbage collector

algorithm inside the javascript engine that automatically removes unused objects from the memory so it is not needed to be done manually in the code

interpreted or just-in-time-compiled

computer processor only understands 0s and 1s

machine code

human readabble javascript code

abstraction over machine code

javascript code compiling or interpreting to machine code which happens inside the javascript engine

multi-paradigm language

paradigm - an approach and mindset of structuring code, which will direct your coding style and technique

three popular paradigms

procedural programming

oop

functional programming

procdeural is what we’ve been doing so far

organizing code in linear way with some functions in between

paradigms - imperative or declarative

prototype-based object-oriented approach

almost everything in javascript is an object except primitive values like numbers, strings, etc.

why we can create an array and use push on it

it is because of prototypal inheritance

we create arrays from an array blueprint which is like a template and this is called the prototype

this prototype contains all the array methods

and the arrays that we create in our code inherits the methods from the blueprint so we can use them on the arrays

javascript is a langauge with first class functions which means functions are treated just as regular variables

we can pass them into other functions and return them from functions which allows functional programming

javascript is a dynamic language

dynamically-typed

no data type definitions

types becomes known at runtime

data type of variable is automatically changed

let x = 23;

x = “Jonas”;

types becomes known when the javascript engine executes our code

concurrency model - how the javascript engine handles multiple tasks happening at the same time

javascript runs in one single thread so it can only do one thing at a time

a thread is like a set of instructions that is executed in the computer’s cpu

the thread is where our code is executed in a machine’s processor

what if we’re executing a long-running task?

it sound like it would block the single thread but we want non-blocking behavior by using event loop

event loop takes long running tasks, executes them in the background and puts them in the main thread once they are finished