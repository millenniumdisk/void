if we want to style the first list item in some list, we can create
a class name and then put it in the first list item in each list
```css
.first-li {
	font-weight: bold;
}
```

a better way is where we can have css automatically figure out which is the first list item element inside of a container without doing it manually
we changed the selector and added a pseudo class to it
first-child will select all the li elements that are the first child elements of its parent elements
get last child
get third child
get odd elements
odd can be even which can be useful for tables styling
```css
li:first-child {
	font-weight: bold;
}

li:last-child {
	font-style: italic;
}

/* li:nth-child(3) {
	color: red;
} */

li:nth-child(odd) {
	color: red;
}
```

won't work because paragraph is not
the very first element of article
header is the first element of article
paragraph should be first element for the css
to work
```css
article p:first-child {
	color: red;
}
```

will work becase paragraph is last element of article
```css
article p:last-child {
	color: red;
}
```

when we mix different multiple elements inside of a parent element, the pseudo class don't work well
they are perfect however for situations where all the child elements are the same like in a list since all child elements are li
pseudo classes we learned are all about matching the existing html structure
there are other types of pseudo classes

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

		<header class="main-header">
			<h1>The Code Magazine</h1>
			<nav>
				<a href="blog.html">Blog</a>
				<a href="#">Challenges</a>
				<a href="#">Flexbox</a>
				<a href="#">CSS Grid</a>
			</nav>
		</header>
		
		<article>
			<header>
				<h2>The Basic Language of the Web: HTML</h2>
				<img src="img/laura-jones.jpg" alt="headshot of laura jones" width="50" height="50" />
				<!-- id is an attribute -->
				<p id="author">Posted by <strong>Laura Jones</strong> on Monday, June 21st 2027</p>
				<img src="img/post-img.jpg" alt="HTML code on a screen" width="500" height="200" />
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
			<p id="copyright">Copyright &copy; 2027 by The Code Magazine.</p>
		</footer>
	</body>
</html>
```

```css
h1, h2, h3, h4, p, li {
	font-family: sans-serif;
	/* color: #444444; */
	color: #444;
}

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
}

h3 {
	font-size: 30px;
}

h4 {
	font-size: 20px;
	text-transform: uppercase;
	text-align: center;
}

p {
	font-size: 22px;
	line-height: 1.5;
}

li {
	font-size: 20px;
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

.main-header {
	background-color: #f7f7f7;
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
}

body {
	/* background-color: blue; */
}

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

article p:last-child {
	color: red;
}
```