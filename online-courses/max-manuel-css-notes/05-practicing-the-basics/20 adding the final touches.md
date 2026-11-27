we use auto as margin value to center the div but there is still space on right of plans cards because we have 3 inline block elements
```css
.plan__list {
	width: 80%;
	margin: auto;
}
```

there are 3 inline-block inside the div so they are not centered so add center value to text-align
```css
.plan__list {
	width: 80%;
	margin: auto;
	text-align: center;
}
```

the 3 elements will now be centered inside their div