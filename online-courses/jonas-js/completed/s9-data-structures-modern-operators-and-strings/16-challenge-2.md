```js

'use strict';

const game = {
    team1: "Bayern Munich",
    team2: "Borrussia Dortmund",
    players: [
        [
            "Neuer",
            "Pavard",
            "Martinez",
            "Alaba",
            "Davies",
            "Kimmich",
            "Goretzka",
            "Coman",
            "Muller",
            "Gnarby",
            "Lewandowski",
        ],
        [
            "Burki",
            "Schulz",
            "Hummels",
            "Akanji",
            "Hakimi",
            "Weigl",
            "Witsel",
            "Hazard",
            "Brandt",
            "Sancho",
            "Gotze",
        ],
    ],
    score: "4:0",
    scored: ["Lewandowski", "Gnarby", "Lewandowski", "Hummels"],
    date: "Nov 9th, 2037",
    odds: {
        team1: 1.33,
        x: 3.25,
        team2: 6.5,
    },
};

// task 1
const data = game.scored.entries();

for (const [index, item] of data) {
    console.log(`Goal #${index + 1}: ${item}`);
}

// answer

for (const [i, player] of game.scored.entries()) {
    console.log(`Goal ${i + 1}: ${player}`);
}

// task 2
const entries = Object.entries(odds);
let result = 0;
for (const x of entries) {
    result += x[1];
}
let ave = result / entries.length();
console.log(ave);

// answer
const odss = Object.values(game.odds);
let average = 0;
for (const odd of odds)
    average += odd;
average /= odds.length;
console.log(average);

// task 3
for (const [key, value] of entries) {
    console.log(`Odd of ${key}: ${value}`);
}

// answer
for (const [team, odd] of Object.entries(game.odds)) {
    const teamStr = team === "x" ? "draw": `victory ${game[team]}`;
    console.log(`Odd of ${teamStr} ${odd}`);
}
// task 4
```