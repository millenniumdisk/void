list selector - contains many elements to apply style to many html elements
```css
h1, h2, h3, h4, p, li {
	font-family: sans-serif;
}
```

it is good practice to not repeat the same property in order to have an easier time changing one property to apply to a lot of elements (ex. font-family to h1, h2, etc.)

wrap the footer in <p> to apply styles to it too in css

descendant selector
select the p elements that are a child of the footer element
using descendant selector may affect other html elements that are not meant to be styled in css if they have the same condition
```css
footer p {
	font-size: 16px;
}
```

nested descendant selector
we want the paragraphs that are inside a header that are inside an article
it is now harder to maintain if the html will change in the future so we need to style the elements with names
```css
article header p {
	font-style: italic;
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

		<header>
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
				<p>Posted by <strong>Laura Jones</strong> on Monday, June 21st 2027</p>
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
				<li>The opening tag</li>
				<li>The closing tag</li>
				<li>The actual element</li>
			</ol>

			<p>
				You can learn more at <a href="https://developer.mozilla.org/en-US/" target="_blank">MDN Web Docs</a>.
			</p>
			

			<h3>Why should you learn HTML?</h3>
			<p>There are countless reasons for learning the fundamental language of the web. Here are 5 of them:</p>

			<ul>
				<li>To be able to use the fundamental web dev language</li>
				<li>To hand-craft beautiful websites instead of relying on tools like Worpress or Wix</li>
				<li>To build web applications</li>
				<li>To impress friends</li>
				<li>To have fun 😃</li>
			</ul>
			<p>Hopefully you learned something new here. See you next time!</p>
		</article>

		<aside>
			<h4>Related posts</h4>
			<ul>
				<li>
					<img src="img/related-1.jpg" alt="person typing on computer" width="75" height="75">
					<a href="#">How to Learn Web Development</a>
					<p>By Jonas Schmedtmann</p>
				</li>
				<li>
					<img src="img/related-2.jpg" alt="lightning strike" width="75" height="75">
					<a href="#">The Unknown Powers of CSS</a>
					<p>By Jim Dillon</p>
				</li>
				<li>
					<img src="img/related-3.jpg" alt="code on screen" width="75" height="75">
					<a href="#">Why JavaScript is Awesome</a>
					<p>By Matilda</p>
				</li>
			</ul>
		</aside>

		<footer>
			<p>Copyright &copy; 2027 by The Code Magazine.</p>
		</footer>
	</body>
</html>
```

```css
h1, h2, h3, h4, p, li {
	font-family: sans-serif;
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

footer p {
	font-size: 16px;
}

article header p {
	font-style: italic;
}
```