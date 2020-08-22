The stylecow's plugin [variables](https://github.com/stylecow/stylecow-plugin-variables) supports also the [@apply rule](http://tabatkins.github.io/specs/css-apply-rule/) suggested by Tab Atkins (no yet a 3wc standard). This allows use a custom property to hold not only a value but also a declaration set. 

# Basic example:

Let's create a custom property with all declarations used to create buttons:
```css
:root {
    --button: {
        padding: 1em;
        display: inline-block;
        border: none;
        text-decoration: none;
    }
}

a.button {
    @apply --button;
}
```
And the css result is:
```css
a.button {
    padding: 1em;
    display: inline-block;
    border: none;
    text-decoration: none;
}
```

# Combine with other variables

You can use standard variables to customize the custom properties in each apply. Example:

```css
:root {
    --button: {
        color: white;
        background: var(--bgColor);
        display: inline-block;
        padding: 1em;
    }
}

.button-red {
    --bgColor: red;
    @apply --button;
}

.button-blue {
    --bgColor: blue;
    @apply --button;
}
```
And the css result is:
```css
.button-red {
    color: white;
    background: red;
    display: inline-block;
    padding: 1em;
}

.button-blue {
    color: white;
    background: blue;
    display: inline-block;
    padding: 1em;
}
```

# Combine with other custom properties

Of course, a custom property can apply another custom property:
```css
:root {
    --button: {
        display: inline-block;
        padding: 1em;
        background: var(--bgColor, red);
        color: var(--textColor, white);
    };
    --big-button: {
        @apply --button;
        padding: 2em;
        font-size: 2em;
    }
}
.button {
    --bgColor: blue;
    @apply --big-button;
}
```
And the css result is:
```css
.button {
    display: inline-block;
    padding: 1em;
    background: blue;
    color: white;
    padding: 2em;
    font-size: 2em;
}
```