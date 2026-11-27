if we want elements to apear side by side where one is to the left and the other to the right, we can make them inline or inline-block but there is another way by using floats

takes out the image out of the document flow just like with an absolutely positioned element

the other elements will float around the element with the float property

the other elements will flow around the float

.author-img {
	float: left;
}

write lorem in vscode html file then press enter

adding a small padding won't do anything because the text that follows the image starts at the very leftmost part of the view which is behind the image

so it is like the image doesn't exist because it is out of flow

the image doesn't affect the surrounding elements

a big padding will make the text move but it is not a good solution

p element starts at the beginning of the container or behind the image
```css
.author {
	padding-left: 10px;
}
```

we can make the p element float
so the p element will start right after the floated image
left can be changed to right to place p to the rightmost place
we have more modern ways of doing all of this (flexbox and css grid)
```css
.author {
	padding-left: 80px;
	padding-top: 10px;
	float: left;
}
```

margin can now be added
```css
.author {
	/* padding-left: 80px; */
	padding-top: 10px;
	float: left;
	margin-left: 20px;
}
```

it is now nicely laid out like a small component

float can have margins around it
.author need margin
```css
.author-img {
	float: left;
	margin-bottom: 20px;
}

.author {
	/* padding-left: 80px; */
	float: left;
	margin-top: 10px;
	margin-left: 20px;
}
```

swap nearby lines in vscode
alt + up key
alt + down key

selecting the elements again by adding new selectors on the same elements is ok

they will only overwrite the previous properties

we want one to float left and the other to float to right so they are in the same line
the gray background will shrink in height because all elements of the container are treated as gone because they became floating elements
only the padding maintains the background color
if the padding is removed, the element will have zero space
height is zero
this is called collapsing element
the element's height has collapsed
the children were like not on the page anymore
```css
h1 {
	float: left;
}

nav {
	float: right;
}
```

floats are not a positioning scheme like absolute positioning but float is another way for elements to be out of flow
we can achieve a floating element with float left or float right

when element is floated, it is removed out of normal flow just like absolute positioning
what's different about floats is that floated elements still have an impact on surrounding elements

text and inline elements will wrap around the floated element
in this, floated elements are different from absolutely positioned elements which have no impact and also not impacted by surrounding elements

container element will not adjust its height to the floated element

```html
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<title>The Basic Language of the web: HTML</title>

		<link href="style.css" rel="stylesheet" />

	</head>
	<body>
		<!--
		<h1>The Basic Language of the Web: HTML</h1>
		<h2>The Basic Language of the Web: HTML</h2>
		<h3>The Basic Language of the Web: HTML</h3>
		<h4>The Basic Language of the Web: HTML</h4>
		<h5>The Basic Language of the Web: HTML</h5>
		<h6>The Basic Language of the Web: HTML</h6>
		-->
		<div class="container">
			<header class="main-header">
				<h1>The Code Magazine</h1>
				<nav>
					<!-- <strong>This is a navigation</strong> -->
					<a href="blog.html">Blog</a>
					<a href="#">Challenges</a>
					<a href="#">Flexbox</a>
					<a href="#">CSS Grid</a>
				</nav>
			</header>
			
			<article>
				<header class="post-header">
					<h2>The Basic Language of the Web: HTML</h2>
					<img
						src="img/laura-jones.jpg"
						alt="headshot of laura jones"
						width="50"
						height="50"
						class="author-img"
					>
					<p id="author" class="author">
						Posted by <strong>Laura Jones</strong> on Monday, June 21st 2027
					</p>
					<img src="img/post-img.jpg" alt="HTML code on a screen" width="500" height="200" class="post-img">
					<button>❤ Like</button>
				</header>

				<p>
					All modern websites and web applications are built using three <em>fundamental</em> technologies: HTML, CSS and JavaScript. These are the languages of the web.
				</p>
				<p>
					In this post, let's focus on HTML. We will learn what HTML is all about, and why you too should learn it.
				</p>

				<h3>What is HTML?</h3>
				<p>
					HTML stands for <strong>H</strong>yper<strong>T</strong>ext <strong>M</strong>arkup <strong>L</strong>anguage. It's a markup language that web developers use to structure and describe the content of a webpage (not a programming language).
				</p>
				<p>
					HTML consists of elements that describe different types of content: paragraphs, links, headings, images, video, etc. Web browsers understand HTML and render HTML code as websites.
				</p>
				
				<p>In HTML, each element is made up of 3 parts:</p>
				<ol>
					<li class="first-li">The opening tag</li>
					<li>The closing tag</li>
					<li>The actual element</li>
				</ol>

				<p>
					You can learn more at <a href="https://developer.mozilla.org/en-US/" target="_blank">MDN Web Docs</a>.
				</p>
				

				<h3>Why should you learn HTML?</h3>
				<p>There are countless reasons for learning the fundamental language of the web. Here are 5 of them:</p>

				<ul>
					<li class="first-li">To be able to use the fundamental web dev language</li>
					<li>To hand-craft beautiful websites instead of relying on tools like Worpress or Wix</li>
					<li>To build web applications</li>
					<li>To impress friends</li>
					<li>To have fun 😃</li>
				</ul>
				<p>Hopefully you learned something new here. See you next time!</p>
			</article>

			<aside>
				<h4>Related posts</h4>
				<ul class="related">
					<li>
						<img src="img/related-1.jpg" alt="person typing on computer" width="75" height="75">
						<a href="#">How to Learn Web Development</a>
						<p class="related-author">By Jonas Schmedtmann</p>
					</li>
					<li>
						<img src="img/related-2.jpg" alt="lightning strike" width="75" height="75">
						<a href="#">The Unknown Powers of CSS</a>
						<p class="related-author">By Jim Dillon</p>
					</li>
					<li>
						<img src="img/related-3.jpg" alt="code on screen" width="75" height="75">
						<a href="#">Why JavaScript is Awesome</a>
						<p class="related-author">By Matilda</p>
					</li>
				</ul>
			</aside>

			<footer>
				<p id="copyright" class="copyright text">Copyright &copy; 2027 by The Code Magazine.</p>
			</footer>
		</div>
	</body>
</html>
```

```css
* {
	/* border-top: 10px solid #1098ad; */
	margin: 0;
	padding: 0;
}

/* PAGE SECTIONS */
body {
	color: #444;
	font-family: sans-serif;

	border-top: 10px solid #1098ad;
	position: relative;
}

.container {
	width: 800px;
	/* margin-left: auto;
	margin-right: auto; */
	margin: 0 auto;
	/* position: relative; */
}

.main-header {
	background-color: #f7f7f7;
	/* padding: 20px;
	padding-left: 40px;
	padding-right: 40px; */
	padding: 20px 40px;
	margin-bottom: 60px;
	/* height: 80px; */
}

nav {
	font-size: 18px;
	/* text-align: center; */
}

article {
	margin-bottom: 60px;
}

.post-header {
	margin-bottom: 40px;
	/* position: relative; */
}

/* element selector when no . */
aside {
	background-color: #f7f7f7;
	/*
	wdith of border is 5px
	style of border as solid
	solid can be changed to dotten or dashed
	shorthand
	instead of border, use border-top
	*/
	/* border: 5px, solid, #1098ad; */
	border-top: 5px, solid, #1098ad;
	border-bottom: 5px, solid, #1098ad;

	/* border-left: 5px, solid, #1098ad;
	border-right: 5px, solid, #1098ad; */
	/* padding-top: 50px;
	padding-bottom: 50px; */
	padding: 50px 0;
	width: 500px;
}

/* SMALLER ELEMENTS */

h1, h2, h3 {
	color: #1098ad;
}

h1 {
	font-size: 26px;

	text-transform: uppercase;
	font-style: italic;
}

h2 {
	font-size: 40px;
	margin-bottom: 30px;
}

h3 {
	font-size: 30px;
	margin-bottom: 20px;
	margin-top: 40px;
}

h4 {
	font-size: 20px;
	text-transform: uppercase;
	text-align: center;
}

p {
	font-size: 22px;
	line-height: 1.5;
	margin-bottom: 15px;
	/* display: inline; */
}

ul, ol {
	margin-left: 50px;
	margin-bottom: 20px;
}

li {
	font-size: 20px;
	margin-bottom: 10px;
	/* display: inline; */
}

li:last-child {
	margin-bottom: 0;
}

/* footer p {
	font-size: 16px;
} */

/* article header p {
	font-style: italic;
} */

#author {
	font-style: italic;
	font-size: 18px;
}

#copyright {
	font-size: 16px;
}

.related-author {
	font-size: 18px;
	font-weight: bold;
}

.related {
	list-style: none;
}

/* header {
	background-color: #f7f7f7;
} */

/* 
body {
	background-color: blue;
}
*/

/* .first-li {
	font-weight: bold;
} */

/*
select all li elements
use a pseudo class with :
then first-child
*/

li:first-child {
	font-weight: bold;
}

li:last-child {
	font-style: italic;
}

li:nth-child(even) {
	/* color: red; */
}

/*
will not work because paragraph
isn't the very first child element of article
*/
article p:first-child {
	color: red;
}

/*
styling links
*/
a:link {
	color: #1098ad;
	text-decoration: none;
}

a:visited {
	/* color: #777; */
	color: #1098ad;
}


a:hover {
	color: orangered;
	font-weight: bold;
	/*
	shorthand multiple values
	text decoration line
	text decoration style
	text decoration color
	dotted can be wavy
	dotted can be removed
	*/
	text-decoration: underline orangered;
}

a:active {
	background-color: black;
	font-style: italic;
}

.post-img {
	width: 100%;
	height: auto;
	/* margin: 100px; */
}

nav a:link {
	/* background-color: orangered;
	margin: 20px;
	padding: 20px;

	display: block; */
	margin-right: 30px;
	margin-top: 10px;
	display: inline-block;

	/* text-align: center; */
}

nav a:link:last-child {
	margin-right: 0;
}

button {
	font-size: 22px;
	padding: 20px;
	cursor: pointer;

	position: absolute;
	/* top: 50px;
	left: 50px; */
	bottom: 50px;
	right: 50px;
}

h1::first-letter {
	font-style: normal;
	margin-right: 5px;
}

/* h2::first-letter {
	font-size: 60px;
} */

/* p::first-line {
	color: red;
} */

h3 + p::first-line {
	color: red;
}

h2 {
	background-color: orange;
	position: relative;
}

h2::before {
	content: "TOP";
	background-color: #ffe70e;
	color: #444;
	font-size: 16px;
	font-weight: bold;
	display: inline-block;
	padding: 5px 10px;
	position: absolute;
	top: -15px;
	right: -25px;
}

/* lvha is order for link visited hover active pseudo classes for link */
/* resolving conflicts */
/* #copyright {
	color: red;
}

.copyright {
	color: blue;
}

.text {
	color: yellow;
}

footer p {
	color: green !important;
} 
*/

/* nav a:link, nav p{
	font-size: 18px;
} */

/* FLOATS */
.author-img {
	float: left;
	margin-bottom: 20px;
}

.author {
	/* padding-left: 80px; */
	float: left;
	margin-top: 10px;
	margin-left: 20px;
}

h1 {
	float: left;
}

nav {
	float: right;
}
```