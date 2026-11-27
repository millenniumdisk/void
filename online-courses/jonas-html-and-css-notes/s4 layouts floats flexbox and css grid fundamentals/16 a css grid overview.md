css grid is a set of css properties to build 2-dimensional layouts

with css grid, we can divide a container element into rows and columns that can be filled with child elements

we can span elements across multiple rows and columns

overlap different elements, etc

css grid is used in 2 dimensional contexts where it allows us to write less nested html and easier-to-read css

css grid is not meant to replace flexbox

they work together

use flexbox and css grid in different situations

1d layout - use flexbox
2d layout - use css grid

grid container is where everything happens

create a grid container with `display: grid;

all the child elements of the container will be the grid items

row axis

column axis

we can't change the direction of the row and column axis unlike in flexbox

it makes css grid easier

grid lines are lines that divide the grids and seperate the columns and rows

if there are 3 columns

there are 4 grid lines for columns

if there are 2 rows

there are 3 grid lines for rows

num of column grid lines = num_of_columns + 1
num of row grid lines = num_of_rows + 1

we can use the grid lines to place a grid item in a specific place in the grid

intersection of grid lines for columns and rows create areas where we can place grid items and the place is called grid cell

grid cells are always created but don't always need to be filled

grid don't need to be filled entirely

we can create spaces between grid items called gutters or gaps

grid track can be a row or a column

3 col and 2 row grid is 2 row track and 3 column tracks

they are called tracks because it is about the space and not the grid items

like in grid cell


over of css grid properties doesn't contain all of the properties

there are a lot of css grid properties not included
```css
/* for grid container with default values */
/*
to establish grid rown and column tracks
one length unit for each track
any unit can be used
new fr fills unused spac
*/
grid-templace-rows: track_size
grid-template-columns: track_size

/* create empty space between tracks */
/* length */
row-gap: 0
/* length */
column-gap: 0

/* gap can be used instead of specifying the row or column gap */
/* length */
gap: 0

/* align items inside rows / columns (horizontally / vertically) */
/* stretch, start, center, end */
justify-items: stretch

/* stretch, start, center, end */
align-items: stretch

/*
align entire grid inside the grid container
only applies if the container is larger than the grid
*/

/* last two properties are less important */
/* start, center, end, ... */
justify-content: start

/* start, center, end, ... */
align-content: start
```

grid items and default values
```css
/* for grid items */
/*
to place a grid item into a specific cell, based on line numbers
span can be used to span an item across more cells
*/
grid-column: start_line / end_line
grid-row: start_line / end_line

/* overwrite justify-items / align-items for single items */

/* start, center, end */
justify-self: stretch

/* start, center, end */
align-self: stretch
```