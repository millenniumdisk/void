css feature

pseudo elements - elements that doesn't exist in the html code or file but we can still select and style in css

pseudo elements examples
- first letter of a paragraph
- first line of of a paragraph or some other text

add :: to use pseudo elements
h1 is styled with text that is italic
make first letter not italic
```css
h1::first-letter {
	font-style: normal;
	margin-right: 5px;
}
```

we selected and styled the pseudo element even if it is not an element in the html code
```css
h2::first-letter {
	font-size: 60px;
}
```

first line in p colored red
```css
p::first-line {
	color: red;
}
```

adjacent element selector / adjacent sibling selector

sibling element - an element that is part of the same parent

elements that are in the same container are siblings

adjacent sibling - sibling that is the next element (right after the element)

add + to use adjacent sibling selector
select p that is after h3s
```css
h3 + p::first-line {
	color: red;
}
```

adjacent sibling selector is sometimes important

most used and most important pseudo element:
- after pseudo element
- before pseudo element

after pseudo element - creates a pseudo element that will be the first child of the selected element

after pseudo element can be useful for some small cosmetic style where we don't want to add a new element to the html code

add top article label

content is required and it can be empty string
```css
h2::after {
	content: "";
}
```

you can see it in the dev tools

by default, pseudo element is an inline element

use inline-block to add padding

use absolute positioning and negative value px
```css
h2 {
	background-color: orange;
}

h2::after {
	content: "TOP";
	background-color: #ffe70e;
	font-size: 16px;
	font-weight: bold;
	display: inline-block;
	padding: 5px 10px;
}
```

top left
```css
h2 {
	background-color: orange;
	position: relative;
}

h2::after {
	content: "TOP";
	background-color: #ffe70e;
	font-size: 16px;
	font-weight: bold;
	display: inline-block;
	padding: 5px 10px;
	position: absolute;
	top: 0;
	left: 0;
}
```

negative length
we can see the pseudo element in dev tools html tree
```css
h2::after {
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
```

after pseudo element means it is the very last element of the selected element

before pseudo element means it is the very first element of the selected element

before can be used instead of after and it will only change in the html tree but not visually because absolute positioning is used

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
					<img src="img/laura-jones.jpg" alt="headshot of laura jones" width="50" height="50">
					<!-- id is an attribute -->
					<p id="author">Posted by <strong>Laura Jones</strong> on Monday, June 21st 2027</p>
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

h2::after {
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
```