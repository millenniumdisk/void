# 05-hoisting-and-the-tdz

function that is converted to a value or variable is blocked scoped

function that is not a value is not blocked scoped

tdz or temporal dead zone is the location where the declared variable is unuseable

var is useable in tdz but it got an undefined value so it is better to use let or const

function is hoisted but a good practice is to always put functions at the top