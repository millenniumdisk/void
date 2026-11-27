not making a real world grid so no fr units is used

use fr units for grid when making real world grid

green element got a height so it will not stretch to fill the entire track height of 250px
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;
}
```

we can align both the tracks inside the grid container and the grid items inside the tracks unlike flexbox where only one item is aligned

sometimes grid items are smaller than the cells that they are in

align grid tracks inside the grid container

the columns and rows inside the grid container

the grid itself is smaller than the grid container

center the tracks horizontally
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
}
```

distribute space evenly between tracks horizontally
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
	justify-content: space-between;
}
```

center tracks vertically
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
	/* justify-content: space-between; */
	align-content: center;
}
```

space-between can be the value of align-content for distributing space vertically and gap is added

space-between can be changed to start and end as values
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;
	gap: 50px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
	/* justify-content: space-between; */
	align-content: space-between;
}
```

the grid is the sum of the width and gap and the height and gap specified in grid-template-columns and grid-template-rows

the grid container is the width and height specified

the elements will shrink to only fit the content because stretch is changed to center in value in align-items which makes elements move in the center vertically inside the cell

only the green element stays big because it got a defined size
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;
	gap: 50px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
	/* justify-content: space-between; */
	align-content: space-between;

	/* aligning items inside cells: moving items around inside cells */
	align-items: center;
}
```

elements will shrink in size horizontally even the green one and move in the center of the cell because center is used as value in justify-items

end can be the value instead of center
```css
.container--2 {
	/* STARTER */
	font-family: sans-serif;
	background-color: black;
	font-size: 40px;
	margin: 40px;

	width: 700px;
	height: 600px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 125px 200px 125px;
	grid-template-rows: 250px 100px;
	gap: 50px;

	/* aligning tracks inside container: distribute empty space */
	justify-content: center;
	/* justify-content: space-between; */
	align-content: space-between;

	/* aligning items inside cells: moving items around inside cells */
	align-items: center;
	justify-items: center;
}
```

use dev tools and turn on grid visualization

override align-items and justify-items in the element

good to use to center items individually
```css
.el--3 {
	align-self: end;
	justify-self: end;
}
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CSS Grid</title>
    <style>
      .el--1 {
        background-color: blueviolet;
      }
      .el--2 {
        background-color: orangered;
      }
      .el--3 {
        background-color: green;
        height: 150px;
      }
      .el--4 {
        background-color: goldenrod;
      }
      .el--5 {
        background-color: palevioletred;
      }
      .el--6 {
        background-color: steelblue;
      }
      .el--7 {
        background-color: yellow;
      }
      .el--8 {
        background-color: crimson;
      }

      .container--1 {
        /* STARTER */
        font-family: sans-serif;
        background-color: #ddd;
        font-size: 30px;
        margin: 40px;

        /* CSS GRID */
				display: grid;
				/* grid-template-columns: 1fr 1fr 1fr auto; */
				grid-template-columns: repeat(4, 1fr);
				/* grid-template-rows: 300px 200px; */
				grid-template-rows: 1fr 1fr;
				/* height: 600px; */

				/* gap: 30px; */
				column-gap: 20px;
				row-gap: 40px;

				/* temporary */
				display: none;
      }

			.el--8 {
				grid-column: 2 / 3;
				grid-row: 1 / 2;
			}

			.el--2 {
				/* grid-column: 1 / 4; */
				grid-column: 1 / -1;
				grid-row: 2;
			}

			.el--6 {
				grid-row: 3 / 5;
			}

      .container--2 {
        /* STARTER */
        font-family: sans-serif;
        background-color: black;
        font-size: 40px;
        margin: 40px;

        width: 700px;
        height: 600px;

        /* CSS GRID */
				display: grid;
				grid-template-columns: 125px 200px 125px;
				grid-template-rows: 250px 100px;
				gap: 50px;

				/* aligning tracks inside container: distribute empty space */
				justify-content: center;
				/* justify-content: space-between; */
				align-content: space-between;

				/* aligning items inside cells: moving items around inside cells */
				align-items: end;
				justify-items: end;
      }

			.el--3 {
				align-self: center;
				justify-self: center;
			}
    </style>
  </head>
  <body>
    <div class="container--1">
      <div class="el el--1">(1) HTML</div>
      <div class="el el--2">(2) and</div>
      <div class="el el--3">(3) CSS</div>
      <div class="el el--4">(4) are</div>
      <div class="el el--5">(5) amazing</div>
      <div class="el el--6">(6) languages</div>
      <!-- <div class="el el--7">(7) to</div> -->
      <div class="el el--8">(8) learn</div>
			<div class="el el--8">(8) learn</div>
    </div>

    <div class="container--2">
      <div class="el el--1">(1)</div>
      <div class="el el--3">(3)</div>
      <div class="el el--4">(4)</div>
      <div class="el el--5">(5)</div>
      <div class="el el--6">(6)</div>
      <div class="el el--7">(7)</div>
    </div>
  </body>
</html>
```