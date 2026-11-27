we can run into problems with the default box model but we can fix those problems

related should have no margin
```css
.related {
	list-style: none;
	margin-left: 0;
}
```

we want space inside so we add padding and not margin
aside will disappear because the element became too big
padding is added to width of element because that is the default box model behavior
the fix is not to manually change the size of aside
we will change the default behavior of the box model
```css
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
	padding: 50px 40px;
	/* width is already defined at the end of file */
	/* width: 500px; */
}
```

the padding will be added to width or height
that is the default behavior of the box model

on an element, if we use box-sizing and add a border-box value to it, the width will be exactly how the element will be regardless of the border, padding or width of the element

the same goes for height

everyone uses this

this property is used on large layouts

add the property to all elements

width and height goes from border to the opposite border of the element when the height and width are specified
includes content area and padding

final width is the width
the same thing goes for height

the default behavior or default box model behavior is content-box value

we want border-box
```css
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
	padding: 50px 40px;
	/* width is already defined at the end of file */
	/* width: 500px; */
	box-sizing: border-box;
}
```

we remove box-sizing that was previously added and apply the property to all elements
```css
* {
	/* border-top: 10px solid #1098ad; */
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}
```

box-sizing does not get inherited so it is in universal selector and not in body

fix h4 in css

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
			<header class="main-header clearfix">
				<h1>The Code Magazine</h1>
				<nav>
					<!-- <strong>This is a navigation</strong> -->
					<a href="blog.html">Blog</a>
					<a href="#">Challenges</a>
					<a href="#">Flexbox</a>
					<a href="#">CSS Grid</a>
				</nav>

				<div class="clear"></div>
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
	box-sizing: border-box;
}

/* PAGE SECTIONS */
body {
	color: #444;
	font-family: sans-serif;

	border-top: 10px solid #1098ad;
	position: relative;
}

.container {
	width: 1200px;
	/* margin-left: auto;
	margin-right: auto; */
	margin: 0 auto;
	/* position: relative; */
}

.main-header {
	background-color: #f7f7f7;
	/* background-color: red; */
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
	padding: 50px 40px;
	/* width is already defined at the end of file */
	/* width: 500px; */
	/* box-sizing: border-box; */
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
	margin-bottom: 30px;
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
	margin-left: 0;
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

.clear {
	clear: both;
}

.clearfix::after {
	clear: both;
	content: "";
	display: block;
}

article {
	/* background-color: green; */
	width: 825px;
	float: left;
}

aside {
	/* background-color: red; */
	width: 300px;
	float: right;
}

footer {
	/* background-color: yellow; */
	clear: both;
}

```