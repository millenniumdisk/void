css box model - how elements are displayed on a web page and how they are sized
each element is a rectangular box
content - actual content of the element (text, images, table, video, etc.)

we can specify the height and width of the content area

border - the border is inside the element and goes around the element (border is outermost part of an element)
padding - the padding is inside the element and it is the space between the content and border
margin - margin is outside of the element and it is the empty space around the element

content, padding and border are visible parts of the element

we use margin to create space between elements in the page

if we want space between two elements, we create a margin in one of the elements

content, padding, border and margin are optional

fill area - area that gets filled with background color or background image

we can specify the height and width of the content area
if we don't define the height and width, the box model will imply them based on the content but the
specified or implied height and width are not the final size of the element because the border and padding
are taken into account
width and height are the specified or implied width or height

default behavior of box model calculating height and width
final element width = left border + left padding + width + right padding + right border
final element height = top border + top padding + height + bottom padding + bottom border

margin is not included because it is not part of the element

we can change the default behavior of calculating height and width