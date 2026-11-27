data can come from the program itself, from the ui or from external sources like web api

collections of data need to be stored in data structures

a simple list of values
use array or set

if we need key value pairs, use an object or a map

with a key value pair, we can describe the values by using the key

in an array or set, we have values without description

data from a web api is in json format

json is just a text but can be converted to javascript objects because it uses the same formatting as javascript objects and arrays

we have an object with count property of 3
and recipes that is an array of 3 items
each are recipes and the items are objects

the values in the object is a key and value pair

since we know they are all recipes, we can use arrays (so we have an array of objects)

there are weakmap and weakset data structures in javascript

not built in javascript are stacks queues linked lists trees and hash tables

use arrays when you need to store values in order and there might be duplicates and when manipulating data because of many useful array methods

sets is for unique values or when high performance or speed is important because searching for an item or deleting an item is 10x faster in sets than in arrays

we can use sets to delete duplicates in an array

maps are better for simple key value storage because of better performance and map keys can be any data type and also easy to iterate and compute the size of the map

objects are easy to write and access data by using . or brackets operator and many are used to objects so many use them for simple key value storage

use maps when you need to map keys to values and need keys that are not strings

if you need functions as values then use objects to use functions or methods and use this keyword to access properties of the same object which is impossible in maps

when working with json data, objects will probably be used unless you want to then convert the objects to maps but that's not usually not something we do

we still use objects all the time but maps are more important than sets