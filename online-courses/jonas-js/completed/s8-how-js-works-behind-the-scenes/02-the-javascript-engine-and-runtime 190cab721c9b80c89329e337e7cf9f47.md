# 02-the-javascript-engine-and-runtime

javascript engine -computer program that executes javascript code

every browser has its own javascript engine

google’s v8 engine powers google chrome and node.js which is javascript runtime we can use to build server side applications with javascript so outside of any browser

any javascript engine always contains a call stack and a heap

the call stack is where our code is executed using execution contexts

the heap is an unstructured memory pool which stores all the objects that our application needs

object in memory is in heap

compilation - entire source code is converted into machine code at once and this machine code is written into a portable file that can be executed on any computer (execution happens after compilation)

interpretation - interpreter runs through the source code and execute it line by line (code is read and executed all at the same time) [conversion to machine code happens right before execution not ahead of time]

just in time compilation - mix of compilation and interpretation (no portable file to execute) [same steps as regular ahead of time compilation and execution happens immediately after compilation]

when code enters javascript engine, it is parsed (read the code) to abstract syntax tree (representation of code inside the engine) by splitting each line into pieces that are meaningful like const or function keywords (also checks for syntax errors) [tree will be used to generate the machine code]

next step is compilation - tree is compiled to machine code

then machine code is executed right away

first run is an unoptimized version of machine code to execute right away after compilation then it is optimized and recompiled in the background while running and repeated many times while unoptimized is swept for the more optimized version

all parsing, compilation and optimization happen in special threads inside the engine that can’t be accessed in the code (completely separate from the main thread running in the call stack executing our code)

javascript runtime in the browser

js runtime - big box or container with all things that we need in order to use javascript in the browser (contains javascript engine)

no engine - no runtime - no javascript

we also need access to web apis (included in javascript runtime)

web api - all related to dom, timers, console.log, fetch api

web apis are functionalities provided to the engine (not part of javascript language)

javascript gets access to these apis through the global window object

callback queue (included in javascript runtime) - data structure that contains all the callback functions that are ready to be executed

we attach event handler functions to dom elements (like a button) to react to certain events

event handler functions - also called callback functions

as the event happens like a click, the callback function will be called

after an event, callback function is put into the callback queue

when the call stack is empty, the callback function is passed to the stack so that it can be executed (this happens by something called the event loop)

event loop - takes callback functions from the callback queue and puts them in the call stack so that they can be executed

event loop is how javascript’s nonblocking concurrency model is implemented

javascript can exist outside of browsers (like in node js)

runtime in node js

got engine and callback queue

we can’t have web apis because the browser provides them (there is c++ bindings and thread pool instead)