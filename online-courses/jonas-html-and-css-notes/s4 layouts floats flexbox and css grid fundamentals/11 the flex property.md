flex property is used to size flex items

we use flex-basis instead of width to set the width of the flex item

set width
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	flex-basis: 100px;
}
```

when the content is bigger, the element extends to fit the content

remove gap to see 100px

flex-basis is a recommendation to the browser but the browser will figure out the best length based on the content

set flex-basis to 200px

no element is 200px because by default flexbox is allowed to shrink elements so they fit the container

that is what flex-shrink: 1 means

we can change that behavior because we want to sometimes

just set it to 0

flex items won't shrink if there's not enough space in the container when 0 is used as value in flex-shrink
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	flex-basis: 200px;
	flex-shrink: 0;
}
```

items are now 200px and doesn't fit the container

flex-shrink: 0 is not always advisable but is needed in some cases

flex-shrink determines if flex box container is allowed to shrink elements if needed or not

flex-grow is the opposite of flex-shrink

flex-grow determines if elements are allowed to grow as large as they can or not

set flex-grow to 1
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	flex-basis: 200px;
	flex-shrink: 0;
	flex-grow: 1;
}
```

nothing changed because it doesn't make sense to have flex-basis

turn flex-basis off

elements will all have the same size and fill the container
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	flex-shrink: 0;
	flex-grow: 1;
}
```

if flex-grow is off, elements will only occupy the space they need
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	flex-shrink: 0;
	/* flex-grow: 1; */
}
```

space is evenly divided to elements when flex-grow is 1

if only one element got flex-grow to 1 and not on all elements, element will adjust to take the remaining space and it is the only element allowed to grow big
```css
.el--1 {
	align-self: flex-start;
	/* order: 2; */
	flex-grow: 1;
}
```

the remaining elements still occupy the space only needed

turn off the flex-grow in the element

if number is the same for all elements, the space remaining will be evenly divided
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	flex-shrink: 0;
	flex-grow: 5;
}
```

one element will get double the remaining space because the rest only set flex-grow to 1
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	flex-shrink: 0;
	flex-grow: 1;
}

.el--1 {
	align-self: flex-start;
	/* order: 2; */
	flex-grow: 2;
}
```

element won't become double in size but only double the size of the remaining space than the other elements

if empty space is 600px
four will get 100px each
the first element will get 200px

set flex-grow in the element to a bigger value
get bigger portion
```css
.el--1 {
	align-self: flex-start;
	/* order: 2; */
	flex-grow: 3;
}
```

we only set flex-grow to 1 on all elements because that is what we usually want

set gap to 10px

set flex to 1 and it will automatically figure out that flex-grow should be 1
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	flex-shrink: 0;
	/* flex-grow: 1; */

	flex: 1;
}
```

always use flex property and don't use the other three individually as best practice

flex-grow is 0, flex-shrink is 0 and flex-basis is 200px but using flex property
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	/* flex-shrink: 0; */
	/* flex-grow: 1; */

	flex: 0 0 200px;
}
```

set flex to 1
```css
.el {
	/* margin-right: 30px; */

	/*
	default values
	flex-grow: 0;
	flex-shrink: 1;
	flex-basis: auto;
	*/

	/* flex-basis: 200px; */
	/* flex-shrink: 0; */
	/* flex-grow: 1; */

	flex: 1;
}
```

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
				gap: 10px;
      }

			.el {
				/* margin-right: 30px; */

				/*
				default values
				flex-grow: 0;
				flex-shrink: 1;
				flex-basis: auto;
				*/

				/* flex-basis: 200px; */
				/* flex-shrink: 0; */
				/* flex-grow: 1; */

				flex: 1;
			}

			.el--1 {
				align-self: flex-start;
				/* order: 2; */
				flex-grow: 2;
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
      <!-- <div class="el el--6">languages</div> -->
      <!-- <div class="el el--7">to</div>
      <div class="el el--8">learn</div> -->
    </div>
  </body>
</html>

```