The stylecow's plugin [variables](https://github.com/stylecow/stylecow-plugin-variables) allows use CSS variables using the [standard w3c syntax](http://www.w3.org/TR/css-variables-1/)

## Basic example

To define a variable, you only have to create a declaration with the name starting by `--`. And to consume it, use the `var()` function:

```css
p {
    /* define the variable "myColor" */
    --myColor: blue;

    /* use the variable */
    background-color: var(--myColor);
}
```

And the css result is:

```css
p {
	background-color: blue;
}
```

## Global variables

All variables placed in `:root` or `html` selectors are available in all css elements:

```css
/* Define global variables in :root */
:root {
    --color1: #689123;
    --color2: rgb(222, 111, 180);
}

/* use the variables in any place */
a {
    color: var(--color1);
    background: var(--color2);
}
```

And the css result is:

```css
a {
	color: #689123;
	background: rgb(222, 111, 180);
}
```

## Variables with default values

The `var()` function accepts a second argument to provide a fallback if the variable is not defined:

```css
/* Define a global variable */
:root {
    --myColor: #689123;
}

/* apply variables with fallback */
div {
    color: var(--myColor, blue);
    background: var(--otherColor, red);
}
```
And the css result is:

```css
div {
	color: #689123;
	background: red;
}
```


## Combine variables with nested rules 

Use the nested rules to create or overwrite scoped variables.

```css
/* Create a global variable */
:root {
    --myColor: #689123;
}


.module1 {
    /* Create the variable "size" inside .module1 */
    --size: 2em;

    /* Use the global and local variables in nested rules */
    h1 {
        font-size: var(--size, 3em);
        color: var(--myColor);
    }
}

.module2 {
    /* Overwrite the "myColor" value locally in .module2 */
    --myColor: red;

    /* Use the variables in nested rules. */
    h1 {
        font-size: var(--size, 3em);
        color: var(--myColor);
    }
}
```

The css result is:

```css
.module1 h1 {
	font-size: 2em;
	color: #689123;
}
.module2 h1 {
	font-size: 3em;
	color: red;
}
```

## Combine variables with @import

You can use the [import](https://github.com/stylecow/stylecow-plugin-import) plugin and combine with variables for a better organization. For example, to save all variables in a file imported by all your css, or to reuse a css code with different variables. Example:

This is our css file with variables:

```css
/* vars.css */

:root {
    --myColor: #689123;
}
```

This the module css that we want reuse:

```css
/* module.css */

.button {
    color: var(--myColor, blue);
    background: var(--otherColor, red);
}
```

And this is the css file where put all things together:

```css
/* Import the variables */
@import "vars.css"

/* Import the css module inside .module-1 */
.module-1 {
	@import "module.css";
}

/* Import css module again inside .module-2 but with local variables */
.module-2 {
	--myColor: blue;
	@import "module.css";
}
```

And the css result is:

```css
.module-1 .button {
	color: #689123;
	background: red;
}
.module-2 .button {
	color: blue;
	background: red;
}
```
