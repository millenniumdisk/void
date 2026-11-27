new fr unit

use fr instead of px to create flexible columns and flexible rows

px gives tracks very rigid dimensions

size always stays the same in columns when px is used when browser is resized

px also causes columns to overflow when shrinked too much and container becomes small

make third column flexible by using 1fr as value

fr is called fractional or fraction

third column will keep expanding to fill the available space

when browser becomes small from resizing, the third column will become small and only fit the contents
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 1fr 150px;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

if there are 2 fr and they have the same value, they will have the same size because they will take the same space from the available space
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 200px 200px 1fr 1fr;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

all columns have the same size
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 1fr 1fr 1fr 1fr;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

only 3 columns will be made
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 1fr 1fr 1fr;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

first column will take double the space than other columns because it got a bigger fr

2fr can be changed to 3fr
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 2fr 1fr 1fr 1fr;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

if value is auto instead of fr, the column will only take the needed space for the content
```css
.container--1 {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* CSS GRID */
	display: grid;
	grid-template-columns: 1fr 1fr 1fr auto;
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

we can create 4 columns with repeat function
same as writing 1fr four times

we can change it to `repeat(3, 1fr)` to get 3 columns but there will be one new row below and it is called an implicit row

the previous rows are explicit rows because they sizes were specified
explicitly defined rows
```css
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
	grid-template-rows: 300px 200px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

implicit row was added automatically because there is no more space in the grid that was defined

we have a way of styling implicit rows but it is not included

fr is available in rows

we need to give the container height first because there's nothing to fill

if there is no height in the container
even adding rows with fr, it will not work
it only worked because there is an element with a height and that height became 1fr
and the other row also got the same height since it is also 1fr
```css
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

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

remove the height so only the contents of the elements will decide the size of the grid items
```css
.el--3 {
	background-color: green;
	/* height: 150px; */
}
```

the size are all the same but it is now decided by the element with the tallest content

add height to container to add empty space that will be taken by the elements with fr units
2fr 1fr can be used
fr unit is more helpful on columns
in most situations it is enough to only define columns and let rows be filled automatically
auto is also available for rows
```css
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
	height: 500px;
	
	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```

second row will shrink to only fit content
```css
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
	grid-template-rows: 1fr auto;
	height: 600px;

	/* gap: 30px; */
	column-gap: 10px;
	row-gap: 40px;
}
```