```js

'use strict';
// key is mins of when event happened
const gameEvents = new Map([
	[17, "GOAL"],
	[36, "Substitution"],
	[47, "GOAL"],
	[61, "Substitution"],
	[64, "Yellow card"],
	[69, "Red card"],
	[70, "Substitution"],
	[72, "Substitution"],
	[76, "GOAL"],
	[80, "GOAL"],
	[92, "Yellow card"],
]);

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
// 90 mins in a game
// task 1
// array
const events = [...new Set(gameEvents.values())];
console.log(events);

// task 2
gameEvents.delete(64);

// task 3

// console.log(`An event happened, on average, every ${90 / gameEvents.size()} minutes`);
const time = [...gameEvents.keys()].pop(); // get last element to get total time but inaccurate if no event happened at overtime
// use time variable instead of 90 mins
console.log(`An event happened, on average, every ${time / gameEvents.size()} minutes`);

// task 4
// we can change key to min and value to event to have readable variable names
for ([key, value] of gameEvents) {
	message1 = key > 45 ? "SECOND HALF" : "FIRST HALF";
	console.log(`${message1} ${key}: ${value}`);
}
```