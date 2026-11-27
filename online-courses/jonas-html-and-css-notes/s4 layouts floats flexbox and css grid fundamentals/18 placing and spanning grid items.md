we let css grid place our items automatically based on html code

we want to be able to manually place elements in a grid cell than the predefined one

turn height off

click grid in dev tools to see guide colors to see grid cell area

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
      }

			.el--8 {
				grid-column: 2 / 3;
			}

      .container--2 {
				display: none;

        /* STARTER */
        font-family: sans-serif;
        background-color: black;
        font-size: 40px;
        margin: 100px;

        width: 1000px;
        height: 600px;

        /* CSS GRID */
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

move element 8 to second column by placing the start value to 2 and end value to 3 where values are grid line numbers

additional row will be created
```css
.el--8 {
	grid-column: 2 / 3;
}
```

put the element to first column with 1 and 2 values to grid-row
```css
.el--8 {
	grid-column: 2 / 3;
	grid-row: 1 / 2;
}
```

put element 2 to first column second row
```css
.el--2 {
	grid-column: 1 / 2;
	grid-row: 2 / 3;
}
```

if the next value after / is just + 1 of the value to the left, we can remove them

same as the previous example
```css
.el--2 {
	grid-column: 1;
	grid-row: 2;
}
```

element spans across two cells because value isn't +1 and is +2 of 1 value

we can use 4 instead of 3 value
```css
.el--2 {
	grid-column: 1 / 3;
	grid-row: 2;
}
```

we don't need to calculate values if we use span 3 to make element span across 3 cells

span 2 or span 1 can be used

span 4 will make element span the whole row
```css
.el--2 {
	/* grid-column: 1 / 4; */
	grid-column: 1 / span 3;
	grid-row: 2;
}
```

if we don't know the number of columns or we don't want to calculate the last column, we can use -1 to span to the end 1 can be changed to 2

spanning also works for rows
```css
.el--2 {
	/* grid-column: 1 / 4; */
	grid-column: 1 / -1;
	grid-row: 2;
}
```

element will span across 2 rows

a new row will be inserted

6 can be changed to 5
```css
.el--6 {
	grid-row: 3 / 6;
}
```

1 / 3 makes element span across 2 rows
3 can be changed to span 2 or span 3
```css
.el--8 {
	grid-column: 2 / 3;
	grid-row: 1 / 3;
}
```

placing items in the same cell and overlap them is possible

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
				display: none;

        /* STARTER */
        font-family: sans-serif;
        background-color: black;
        font-size: 40px;
        margin: 100px;

        width: 1000px;
        height: 600px;

        /* CSS GRID */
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