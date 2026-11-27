css grid and flexbox will now have a link
```html
<nav>
	<!-- <strong>This is a navigation</strong> -->
	<a href="blog.html">Blog</a>
	<a href="#">Challenges</a>
	<a href="#flexbox.html">Flexbox</a>
	<a href="#css-grid.html">CSS Grid</a>
</nav>
```

use display and put the value flex on any container element that got children elements
class name can be anything
use flex in flexbox.css and elements will move side by side without using floats
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 40px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
}

elements are called flex items because they are the child elements of the flex container

each elements occupies exactly the space that it needs for its content

smaller text
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
}
```

gray is the rest of the container

bigger text
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
}
```

horizontally each element takes exactly the space needed for its content

vertically by default all flex items are as tall as the tallest element

where the third element is the tallest because it is set in its selector

taller
```css
.el--3 {
	background-color: green;
	height: 250px;
}
```

no height
```css
.el--3 {
	background-color: green;
	/* height: 150px; */
}
```

elements will only occupy the space needed for content

flexbox is powerful

vertical centering is one of most useful applications of flexbox

align items to center vertically with align-items and value is center
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: center;
}
```

flex container still takes the height of the highest element which is the third element

the other elements only takes the space they need for content

items start at the top most part of container with flex-start in align-items
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: flex-start;
}
```

put items at the bottom most part of the container with flex-end in align-items
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: flex-end;
}
```

default value of align-items is stretch

all element will stretch as tall as the tallest element
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: stretch;
}
```

if we can't use flexbox, it is hard to make all elements except third element to be center by adding a margin and guess the value to make it looked centered

selecting each element can be done with a class but it is still hard and tedious

it is automatic centering with flexbox

we can horizontally center

use justify-content with center as value to center items horizontally inside the container
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: center;
	justify-content: center;
}
```

space will be between elements but no space at the left most and right most corners
by using space-between in justify-content
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 30px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: center;
	justify-content: space-between;
}
```

space size is the same in all places

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Flexbox</title>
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

      .container {
        /* STARTER */
        font-family: sans-serif;
        background-color: #ddd;
        font-size: 30px;
        margin: 40px;

        /* FLEXBOX */
				display: flex;
				align-items: center;
				justify-content: space-between;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <div class="el el--1">HTML</div>
      <div class="el el--2">and</div>
      <div class="el el--3">CSS</div>
      <div class="el el--4">are</div>
      <div class="el el--5">amazing</div>
      <div class="el el--6">languages</div>
      <div class="el el--7">to</div>
      <div class="el el--8">learn</div>
    </div>
  </body>
</html>

```