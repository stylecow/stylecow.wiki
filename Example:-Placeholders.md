The stylecow's plugin [extend](https://github.com/stylecow/stylecow-plugin-extend) allows create placeholders like SASS but using the [syntax proposed by Tab Atkins](http://tabatkins.github.io/specs/css-extend-rule/#placeholder-selector).

## Basic example

Let's say we want a placeholder containing the css code for all buttons used in our website:

```css
/* here's the placeholder */
%button {
	display: inline-block;
	padding: 0.5em 1em;
}

/* The class .button uses the placeholder */
.button {
	@extend %button;
}

/* And .button-warning too, but with extra properties */
.button-warning {
	@extend %button;
	background: red;
	color: white;
}
```

The css result is:

```css
.button,
.button-warning {
	display: inline-block;
	padding: 0.5em 1em;
}
.button-warning {
	background: red;
	color: white;
}
```

## Placeholder combined with more selectors

Our placeholder can be combined with other selectors. For example, we want the button is displayed as block if it has the class `is-block`.


```css
/* here's the placeholder */
%button {
	display: inline-block;
	padding: 0.5em 1em;
}
/* combine the placeholder with a class */
%button.is-block {
	display: block;
}

/* The class .button uses the placeholder */
.button {
	@extend %button;
}

/* And .button-warning too, but with extra properties */
.button-warning {
	@extend %button;
	background: red;
	color: white;
}
```

The css result is:

```css
.button,
.button-warning {
	display: inline-block;
	padding: 0.5em 1em;
}
.button.is-block,
.button-warning.is-block {
	display: block;
}
.button-warning {
	background: red;
	color: white;
}
```

## Placeholders combined with nested rules

To simplify the previous example, we can use nested rules:

```css
%button {
	display: inline-block;
	padding: 0.5em 1em;

	&.is-block {
		display: block;
	}
}

.button {
	@extend %button;
}

.button-warning {
	@extend %button;
	background: red;
	color: white;
}
```

And the css result is the same:

```css
.button,
.button-warning {
	display: inline-block;
	padding: 0.5em 1em;
}
.button.is-block,
.button-warning.is-block {
	display: block;
}
.button-warning {
	background: red;
	color: white;
}
```

## Placeholders extending other placeholders

A rule with a placeholder can extend other placeholders. Example:

```css
/* Here's or basic placeholder */
%button {
	display: inline-block;
	padding: 0.5em 1em;
}

/* This other placeholder extends %button */
%button-block {
	@extend %button;
	display: block;
}

/* And now use them */
.button {
	@extend %button;
}

.button-block {
	@extend %button-block;
}

.button-warning {
	@extend %button;
	background: red;
	color: white;
}

.button-warning-block {
	@extend %button-block;
	background: red;
	color: white;
}
```

And the css result:

```css
.button-block,
.button-warning-block,
.button,
.button-warning {
	display: inline-block;
	padding: 0.5em 1em;
}
.button-block,
.button-warning-block {
	display: block;
}
.button-warning {
	background: red;
	color: white;
}
.button-warning-block {
	background: red;
	color: white;
}
```

## Placeholders combined with variables

If your placeholder has variables and it's used in a context where these variables are defined, a copy of the placeholder will be created with the new values. This is something similar to *mixins* but using the same syntax of placeholders. Let's see an example:

```css
/* This is the placeholder. It has two variables to customize the background and text color */
%button {
	background: var(--bgcolor, black);
	color: var(--txtcolor, white);
	display: inline-block;
	padding: 0.5em 1em;
}

/* This class uses the buton as is */
.button {
	@extend %button;
}

/* This other class too */
.button-block {
	@extend %button;
	display: block;
}

/* But this class define diferent values for the variables */
.button-warning {
	--bgcolor: red;
	--txtcolor: white;
	@extend %button;
}
```

And the css result is:

```css
.button,
.button-block {
	background: black;
	color: white;
	display: inline-block;
	padding: 0.5em 1em;
}
.button-block {
	display: block;
}
.button-warning {
	background: red;
	color: white;
	display: inline-block;
	padding: 0.5em 1em;
}
```
