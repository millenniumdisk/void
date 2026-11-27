aligning flex items
how to create space between them

align-items and justify-content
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
	justify-content: flex-start;
}
```

gap is another important property

align-self applies to flex items

using align-items applies to all flex items

we can override that by using align-self which only applies to one element

make only one element not be applied by align-items in flex container by using align-self

move to top
```css
.el--1 {
	align-self: flex-start;
}
```

changing the height of the other element which is tallest will also stretch element 5

stretch element 5
```css
.el--5 {
	align-self: stretch;
}
```

changing the order in which flex items are displayed on the page can be helpful when we are adapting a bigger layout to a small layout for mobile screens

default value for all elements is always 0

move element to first position

specify a value lower than 0

order isn't 0 1 2 3 4 5 for items

it is all 0 for all items

put a value lower than 0 to make element 6 be the first positioned element
```css
.el--6 {
	order: -1;
}
```

move item to last position by using a value higher than 0
```css
.el--5 {
	align-self: stretch;
	order: 1;
}
```

new last element because higher than 1
```css
.el--1 {
	align-self: flex-start;
	order: 2;
}
```

common
center, space-between or space-around

there are two ways to add space to flex items
one of that is to put a margin to all items
but we need to remove the right margin for the last element which takes time
it is nice to have the definition of the gap between elements in the container
so we have all the definitions of how flex items look like right in the container
```css
.el {
	margin-right: 40px;
}
```

add gap between flex items
```css
.container {
	/* STARTER */
	font-family: sans-serif;
	background-color: #ddd;
	font-size: 32px;
	margin: 40px;

	/* FLEXBOX */
	display: flex;
	align-items: center;
	justify-content: flex-start;
	gap: 30px;
}
```

none of the flex items got a margin so no need to remove the margin in the last element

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
        font-size: 32px;
        margin: 40px;

        /* FLEXBOX */
				display: flex;
				align-items: center;
				justify-content: flex-start;
				gap: 30px;
      }

			.el {
				/* margin-right: 30px; */
			}

			.el--1 {
				align-self: flex-start;
				/* order: 2; */
			}

			.el--5 {
				align-self: stretch;
				order: 1;
			}

			.el--6 {
				order: -1;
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
      <!-- <div class="el el--7">to</div>
      <div class="el el--8">learn</div> -->
    </div>
  </body>
</html>
```