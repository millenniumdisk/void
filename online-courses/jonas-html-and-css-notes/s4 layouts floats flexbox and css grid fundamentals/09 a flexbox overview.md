flexbox
- a set of related css properties for building 1-dimensional layouts
- empty space inside a container element can be automatically divided by its child elements which then makes the browser take away a lot of work that web developers had to do previously like defining width and in flexbox it will happen automatically
- makes it easy to automatically align items to one another inside a parent container both horizontally and vertically
- solves common problems like vertical centering and creating equal-height columns which were hard problems but now very simple to solve
- perfect for replacing floats which results to writing fewer and cleaner html and css code which means it is easy to maintain websites in the long run and write less

flex container - element we want to use flexbox on

create a flex container by adding the flex value to display
```css
.container {
	display: flex;
}
```

all the direct children of the flex container will become flex items

main axis - direction in which flex items are laid out (left to right by default)

cross axis - the other perpendicular axis (up to down by default)

we can change the direction of the main axis and cross axis

we can align elements along the main axis and along the cross axis in different ways

for flex container and default values
```css
.container {
	display: flex;
	
	/* create space between items without using margin */
	/* takes a length value */
	gap: 0;
	
	/* align items along main axis (horizontally by default) */
	/* flex-end, center, space-between, space-around and space-evenly are the values */
	justify-content: flex-start;

	/* align items along cross axis (vertically by default) */
	/* flex-start, flex-end, center and baseline are the values*/
	align-items: stretch;

	/* define which is the main axis */
	/* row-reverse, column and column-reverse are the values */
	flex-direction: row;

	/* allow items to wrap into a new line if they are too large */
	/* wrap and wrap-reverse are the values */
	flex-wrap: nowrap;

	/* only applies when there are multiple lines (flex-wrap: wrap) */
	/* flex-start, flex-end, center, space-between and space-around are the values */
	align-content: stretch;
}
```

for flex items and default values
1 to 3 are important and 5 to 6 are used in advanced flexbox  techniques / css
```css
.item {
	/* to overwrite align-items effect for individual flex items */
	/* stretch, flex-start, flex-end, center and baseline are the values */
	align-self: auto;

	/* to allow an element to grow (0 means no, 1+ menas yes) */
	/* takes an integer value */
	flex-grow: 0;

	/* to allow an element to shrink (0 means no, 1+ means yes */
	/* takes an integer value */
	flex-shrink: 1;

	/* to define an item's width, instead of the width property */
	/* takes a length value */
	flex-basis: auto;

	/* recommended shorthand for flex-grow, shirnk and basis */
	/* takes an integer, integer and length value */
	flex: 0 1 auto;

	/* controls order of items (-1 makes item first, 1 makes it last) */
	/* takes an integer value */
	/* can be used to change the order of the flex items visually on the page without changing their order in the source code */
	order: 0;
}
```
