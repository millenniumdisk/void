# 26-functions-calling-other-functions

function foo1(num1) {

return num1 * num1;

}

function foo2(first, second) {

const calculated_number = foo1(28);

return calculated_number * 10;

}

console.log(foo2(45, 83));