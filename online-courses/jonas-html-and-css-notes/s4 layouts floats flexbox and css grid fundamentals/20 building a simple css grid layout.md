make container that contains header, article, aside and footer be the grid container

there is already a selector for container and in the real world we use that existing selector but we separate it

putting grid as value to display won't do anything because css grid places its items into rows by default
```css
.container {
	display: grid;
}
```

second coloumn is 300px but the first column takes all the remaining space

1fr can be 2fr or any fr because it is the only fr
```css
.container {
	display: grid;
	grid-template-columns: 1fr 300px;
}
```

we want header to take space of 2 cells

we can use span 2 or -1 to go to the end column
```css
.main-header {
	grid-column: 1 / span 2;
	grid-column: 1 / -1;
}
```

also takes 2 cells
```css
footer {
	grid-column: 1 / -1;
}
```

remove margins that are vertical in the items of grid container

add space vertically as row-gap
```css
.container {
	display: grid;
	grid-template-columns: 1fr 300px;
	column-gap: 75px;
	row-gap: 60px;
}
```

we didn't add any grid-template-row so we let css grid adjust the rows to its content

it is common to only define columns

rows are defined by their content

make items not stretch but fit content at start with align-items set to start
```css
.container {
	display: grid;
	grid-template-columns: 1fr 300px;
	column-gap: 75px;
	row-gap: 60px;
	align-items: start;
}
```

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
					<a href="#flexbox.html">Flexbox</a>
					<a href="#css-grid.html">CSS Grid</a>
				</nav>

				<div class="clear"></div>
			</header>
			
			<!-- !div is only needed for flexbox -->
			<!-- <div class="row"> -->
			<article>
				<header class="post-header">
					<h2>The Basic Language of the Web: HTML</h2>

					<div class="author-box">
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
					</div>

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
					<li class="related-post">
						<img src="img/related-1.jpg" alt="person typing on computer" width="75" height="75">

						<div>
							<a href="#" class="related-link">How to Learn Web Development</a>
							<p class="related-author">By Jonas Schmedtmann</p>
						</div>

					</li>
					<li class="related-post">
						<img src="img/related-2.jpg" alt="lightning strike" width="75" height="75">
						
						<div>
							<a href="#" class="related-link">The Unknown Powers of CSS</a>
							<p class="related-author">By Jim Dillon</p>
						</div>

					</li>
					<li class="related-post">
						<img src="img/related-3.jpg" alt="code on screen" width="75" height="75">
						<div>
							<a href="#" class="related-link">Why JavaScript is Awesome</a>
							<p class="related-author">By Matilda</p>
						</div>
					</li>
				</ul>
			</aside>
			<!-- </div> -->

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
	display: flex;
}

.main-header {
	background-color: #f7f7f7;
	/* background-color: red; */
	/* padding: 20px;
	padding-left: 40px;
	padding-right: 40px; */
	padding: 20px 40px;
	/* margin-bottom: 60px; */
	/* height: 80px; */
}

nav {
	font-size: 18px;
	/* text-align: center; */
}

article {
	/* margin-bottom: 60px; */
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

/* 
.author-img {
	float: left;
	margin-bottom: 20px;
}

.author {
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
	width: 825px;
	float: left;
}

aside {
	width: 300px;
	float: right;
}

footer {
	clear: both;
} */

.main-header {
	display: flex;
	align-items: center;
	justify-content: space-between;
}

.author-box {
	display: flex;
	align-items: center;
	margin-bottom: 15px;
}

.author {
	margin-bottom: 0;
	margin-left: 15px;
}

.related-post {
	display: flex;
	align-items: center;
	gap: 20px;
	margin-bottom: 30px;
}

.related-link:link {
	font-size: 17px;
	font-weight: bold;
	font-style: normal;
	margin-bottom: 5px;
	display: block;
}

.related-author {
	margin-bottom: 0;
	font-size: 14px;
	font-weight: normal;
	font-style: italic;
}

/* !flexbox */
/* .row {
	display: flex;
	align-items: flex-start;
	gap: 75px;
	margin-bottom: 60px;
}

article {
	flex: 1;
	margin-bottom: 0;
}

aside {
	flex: 0 0 300px;
} */

/* css grid layout */

.container {
	display: grid;
	grid-template-columns: 1fr 300px;
	column-gap: 75px;
	row-gap: 60px;
	align-items: start;
}

.main-header {
	/* grid-column: 1 / span 2; */
	grid-column: 1 / -1;
}

article {

}

aside {

}

footer {
	grid-column: 1 / -1;
}
```