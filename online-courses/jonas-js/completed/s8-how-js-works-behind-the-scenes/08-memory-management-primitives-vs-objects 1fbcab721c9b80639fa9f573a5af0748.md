# 08-memory-management-primitives-vs-objects

memory is automatically managed in javascript

memory lifecycle

allocate memory - when declaring variables with a value

use memory - when code is running and variables are updated

release memory - when variables are not needed, it is deleted from memory so the freed memory can be used to other things

primitives

number

string

boolean

undefined

null

symbol

bigint

objects

object literal

arrays

functions and more

primitives are stored in call stack while objects are stored in the heap

when a variable contains an object in the call stack, it only got a reference or address to where the object is stored in the heap

copying this address to another variable to copy the object only copies the address so the object in the heap can be modified by using another variable