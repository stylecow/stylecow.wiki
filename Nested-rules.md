The stylecow's plugin [nested-rules](https://github.com/stylecow/stylecow-plugin-nested-rules) allows to nest rules inside other rules, to avoid repetition of selectors. The syntax is taken from [tab atkins spect propostion](http://tabatkins.github.io/specs/css-nesting/) but it works also without need to wrap the nested rules inside curl brackets.

## Basic example

Let's say you want to write styles for elements inside the class `.post`. Instead of prepend this class in all your selectors, you can write in this way:

```css
.post {
    h1 {
        font-size: 2em;
    }
    p {
        font-size: 0.9em;
    }
}
```

And stylecow converts to:

```css
.post h1 {
	font-size: 2em;
}
.post p {
	font-size: 0.9em;
}
```

## Join selectors

As you can see in previous example, the rules tree is flatten in simple rules and all selectors begins with `.post`. By default the parent selector is prepended to the nested selector but you can change this behaviour usign the combinator `&`:

```css
.post {
    &.is-hidden {
        display: none;
    }

    .post-list & {
        border: solid 1px #ccc;
    }
    & p {
        font-size: 0.9em;
    }
}
```

And the result is:

```css
.post.is-hidden {
	display: none;
}
.post-list .post {
	border: solid 1px #ccc;
}
.post p {
	font-size: 0.9em;
}
```
Now we choose where the parent selector will be placed. In the first case, we want `.post` and `.is-hidden` glued, so the `&` combinator is glued. In the second case we want change the order of the selectors (the nested selector first and the parent selector last) so the `&` combinator is placed after. The third case is the default behaviour, so the `&` shouldn't be neccesary.

## Nested media

Another usefull thing of the nested rules is we can insert media queries everywhere, and stylecow will resolve the rules. For example:

```css
.post {
    > header {
        h1 {
            font-size: 2em;

            @media (min-width: 750px) {
                font-size: 4em;
            }
        }
    }
}
```

Stylecow converts this code to:

```css
.post > header h1 {
	font-size: 2em;
}

@media (min-width: 750px) {
	.post > header h1 {
		font-size: 4em;
	}
}
```
As you can see, you don't have to write the full selector again for this media query, just insert the media query in the same place than the other declarations.

## Media inside media

You can insert media queries inside other mediaqueries. Stylecow join them using the `and` keyword. For example:

```css
.post {
    h1 {
        font-size: 2em;

        @media (min-width: 750px) {
            font-size: 4em;

            @media (max-width: 1200px) {
                color: blue;
            }
        }
    }
}
```

Stylecow converts this code to:

```css
.post h1 {
	font-size: 2em;
}

@media (min-width: 750px) {
	.post h1 {
		font-size: 4em;
	}
}
@media (min-width: 750px) and ((max-width: 1200px)) {
	.post h1 {
		color: blue;
	}
}
```