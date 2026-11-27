three big array methods to perform data transformations (create new arrays)

map
filter
reduce

map - similar to forEach but map creates a new array based on the original array

map takes an array and loops over that array

map applies callback function that we specify in code to each item every iteration

we can multiply each element of the original array by 2 and get a new array

it maps the values of the original array to a new array

map returns a new array containing the reults of applying an operation on all original array elements

map is more useful than forEach

filter - used to filter for elements in the original array which satisfy a certain condition

we can use filter to only get elements that are greater than 2

only the elements that pass the test that we specified will make it into the new filtered array that is returned

filter returns a new array containing the array elements that passed a specified test condition

elements with condition that is true will be included in the new array that filter returns

reduce - boils or reduces all array elements to one single value (ex. adding all elements together)

reduce can be used to add all elements of an array together or do other things

to add all elements in the array, we need to specify an accumulator variable and reduce loops over the array and adds the current element onto the accumulator and at the end of the loop we have the total sum of all elements

the process reduced the original array to one single value

the value is returned so there is no new array