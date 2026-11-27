<img> - image element doesn't have any content and don't have a closing tag so add a slash to it (<img />). specifying the width only will make the image keep its aspect ratio.
```html
<img src="post-img.jpg" alt="HTML code on a screen" width="500" height="200"/>
```

attributes - data used to describe elements. we can specify attributes also on some other html elements

language
```html
<html lang="en">
	<!-- code block here --->
</html>
```

we should always set the character set
<meta> - data about the data (metadata)
UTF-8 - all the simple characters in the english language
```html
<meta charset="UTF-8" />
```

alt attribute - alternative text attribute that describe what the image is about (always add alt) [allows search engines to know what is in the image and assist people with assistive technologies like screen readers]

```html
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<title>The Basic Language of the web: HTML</title>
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

		<h1>The Code Magazine</h1>

		<h2>The Basic Language of the Web: HTML</h2>

		<img src="laura-jones.jpg" alt="headshot of laura jones" width="50" height="50" />

		<p>Posted by <strong>Laura Jones</strong> on Monday, June 21st 2027</p>

		<img src="post-img.jpg" alt="HTML code on a screen" width="500" height="200" />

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

	</body>
</html>
```