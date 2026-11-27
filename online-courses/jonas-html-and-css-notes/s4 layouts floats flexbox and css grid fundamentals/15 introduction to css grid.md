starter file of css grid

there are two container elements

turn off the element by putting none value to display

element will be removed in the page
```css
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
```

css grid is the most modern way of building layouts and also the most complete one and easiest way of building layouts (if fundamentals is only used)

setting a simple grid takes 1 min

in css grid we have grid container and grid items

make the element a grid container with grid as value in display

we need to define our two dimension layout to change appearance of grid

they are the columns and rows
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 40px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
}
```

we can add as many values as we want and we will get 250px as width of first column and 150px as the second column and we will see extra space because grid container is big

create two columns by putting two length values in grid-template-columns
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 40px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 250px 150px;
}
```

use dev tools and hover on element in grid and we can turn on grid visualization to see measurements

after creating columns, elements will be displayed in columns and rows

as many rows will be created as necessary

add more columns
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 100px 150px;
}
```

if new element at the end is added, it will create a new row to accomodate all content in grid container and the rest of the new row will be empty
```html
<div class="container--1">
	<div class="el el--1">(1) HTML</div>
	<div class="el el--2">(2) and</div>
	<div class="el el--3">(3) CSS</div>
	<div class="el el--4">(4) are</div>
	<div class="el el--5">(5) amazing</div>
	<div class="el el--6">(6) languages</div>
	<div class="el el--7">(7) to</div>
	<div class="el el--8">(8) learn</div>
	<div class="el el--8">(8) learn</div>
</div>
```

grid elements stretch by default in the entire cell

the entire row will have the height of the tallest element in that row

if no tallest element, the other elements will become small to only fit the contents
```css
.el--3 {
	background-color: green;
	/* height: 150px; */
}
```

first row with 300px and second row with 200px as height

the element with a 150px height won't stretch and still have 150px height
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 100px 150px;
	grid-template-rows: 300px 200px;
}
```

in a simple grid, all you need is to have columns

but you can also define the rows if you want by giving an explicit height

we can specify gap in css grid

gap is the only way of defining space between the grid items

always use gap and not margin

gap was grid-gap before but it became only gap when gap was added to flexbox

grid-gap is the same as gap and it will also work

add space with gap
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 100px 150px;
	grid-template-rows: 300px 200px;

	gap: 30px;
}
```

we can specify separate values for column gap and row gap in css grid but not in flexbox

add space with gap for column and row
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 100px 150px;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 30px;
	row-gap: 60px;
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
        /* height: 150px; */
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
				grid-template-columns: 200px 200px 100px 150px;
				grid-template-rows: 300px 200px;

				/* gap: 30px; */
				column-gap: 30px;
				row-gap: 60px;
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
      <div class="el el--7">(7) to</div>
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