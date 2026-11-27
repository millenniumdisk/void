inheritance - the values of some properties or styles get passed from parent to child html element
mostly text properties get inherited
not all properties can be inherited
user agent stylesheet means default value of element (can be seen in devtools)

we use body to set some styles because body element is parent of all other elements
```css
body {
	color: red;
}
```

even if property value from body get inherited, it is overridden by other properties after inheriting the value
when there is another same property, the inherited property is changed
inherited values have the lowest priority

set the property we are interested in the body to gray
we only declare the value in the body
value will be inherited for all rules that do not have color declaration
font-family will get inherited
values are only inherited in body
it is not conflicting selectors
body selector is not selecting all elements
border-top won't apply to all elements
border-top will only get applied once to the body
```css
body {
	color: #444;
	font-family: sans-serif;

	border-top: 10px solid #1098ad;
}
```

small example
```html
<body>
	<nav>
		This is a navigation
	</nav>

	<h1>Programming Notes</h1>

	<p>
		This is a paragraph
	</p>
</body>
```
h1 will have some properties overridden
color and font-size of h1 is overwritten
```css
body {
	color: #444444;
	font-size: 16px;
	font-family: sans-serif;

	border-top: 10px solid #1098ad;
}

h1 {
	color: red;
	font-size: 30px;

	text-transform: uppercase;
}
```

will get inherited:
font-family
font-size
font-weight
font-style
color
line-height
letter-spacing
text-align
text-transform
text-shadow
list-style
etc.

if we want to change font-size of links, we can put a class to all of those links
and use the class to change the font-size
but we can also add a descendant selector instead
```css
nav a:link {
	font-size: 18px;
}
```

a new paragraph may be added and we also want the font-size to be the same as the links
```html
<nav>
	<p>This is a navigation</p>
	<a href="blog.html">Blog</a>
	<a href="#">Challenges</a>
	<a href="#">Flexbox</a>
	<a href="#">CSS Grid</a>
</nav>
```

we can add a new descendant selector
```css
nav a:link, nav p{
	font-size: 18px;
}
```

so we change p element to strong element
```html
<nav>
	<strong>This is a navigation</strong>
	<a href="blog.html">Blog</a>
	<a href="#">Challenges</a>
	<a href="#">Flexbox</a>
	<a href="#">CSS Grid</a>
</nav>
```

we can try but it is overridden by a p selector
```css
nav {
	font-size: 18px;
}
```

universal selector selects all element on the page
useful when we want a certain property to be applied but it is not inherited
so if we have a color we want on all elements, we can put it on universal selector
but color can get inherited so it is ok to put it in body
border-top doesn't get inherited though so we can put it in universal selector
```css
* {
	border-top: 10px solid #1098ad;
}
```

universal selector got the lowest priority so it can be overridden
we can see only one got a red border-top
```css
* {
	border-top: 10px solid #1098ad;
}

body {
	color: #444;
	font-family: sans-serif;

	border-top: 10px solid red;
}
```
universal selector applies to all elements and there is no inheritance
any style in body gets inherited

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
				<!-- <strong>This is a navigation</strong> -->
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
			<p id="copyright" class="copyright text">Copyright &copy; 2027 by The Code Magazine.</p>
		</footer>
	</body>
</html>
```

```css
* {
	/* border-top: 10px solid #1098ad; */
}

body {
	color: #444;
	font-family: sans-serif;

	border-top: 10px solid #1098ad;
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

nav {
	font-size: 18px;
}
```