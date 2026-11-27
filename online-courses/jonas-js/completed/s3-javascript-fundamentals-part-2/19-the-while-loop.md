# 38-the-while-loop

code1

let rep = 1

while(rep ≤= 10) {

console.log(`Repetition ${rep}`);

rep++;

}

//Math.trunk() removes decimal

let dice = Math.trunk(Math.random() * 6) +1;

while(dice != 6) {

console.log(`Rolled: ${dice}`);

dice = Math.trunk(Math.random() * 6) +1;

if(dice === 6) console.log(”Loop ending”);

}