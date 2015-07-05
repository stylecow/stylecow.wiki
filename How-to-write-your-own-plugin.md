Creating a plugin for stylecow is very easy. A plugin is only a task or some tasks that transform the ast code according to your needs using [the API](https://github.com/stylecow/stylecow-core/wiki/The-API). For example, let's create a plugin that searches for all functions called `image-url()` and replaces for `url()` fixing the paths of the images:

```js
// my-plugins/image-url.js

module.exports = function (stylecow) {

    stylecow.addTask({
        fn: function (ast) {
            //search all image-url functions in the code
            ast.getAll({
                type: 'Function',
                name: 'image-url'
            })
            .forEach(function (fn) {
                //change the function name image-url -> url
                fn.name = 'url';

                //get the "String" that contains the url and prepend the images directory path
                var string = fn.get('String');
                string.name = '/assets/images' + string.name;
            });
        }
    });
};
```

And to execute it, you can add this module in your `stylecow.json` file:

```json
{
    "files": [
        {
            "input": "styles.css",
            "output": "styles.min.css",
            "map": "styles.min.map"
        }
    ],
    "support": {
        "explorer": 8,
        "firefox": 30,
        "chrome": 35,
        "safari": 5,
        "opera": 22,
        "android": 4,
        "ios": 6
    },
    "plugins": [
        "color",
        "variables",
        "nested-rules"
    ],
    "modules": [
        "my-plugins/image-url",
    ],
    "code": "minify"
}
```

## Tasks filtering elements:

The previous plugin works fine in most cases, but instead search for all "image-url" functions globally, is better to assign a "filter" to this tasks, so the task will be executed individually for each "image-url" found:

```js
module.exports = function (stylecow) {

    stylecow.addTask({
        filter: {
            type: 'Function',
            name: 'image-url'
        },
        fn: function (fn) {
            //change the function name image-url -> url
            fn.name = 'url';

            //get the "String" that contains the url and append the images directory path
            var string = fn.get('String');
            string.name = '/assets/images' + string.name;
        }
    });
};
```

The "filter" property is used to filter the elements of the css that execute this task. If it's not defined (as in the first example) it will be executed in the root element. But a good practice is to assign a filter to the tasks, to avoid conflicts with other tasks and for performance.

## Combining tasks

The tasks are executed recursively through all elements of the css. Each task can be executed before or after the children (by default is after). This means that, for example, if you have two tasks, one affects to functions and other to its arguments, the task affecting to functions will be executed when its arguments are converted (after its children).

Let's say, for example, we create two tasks. One search for all "brand-color" keyword and replace by "rgb(100, 150, 200)" (the rgba color value). Other task search for all functions named "no-red" and change the red value of rgb/rgba functions to 0.

In other words, we want this css code:

```css
.foo {
    color: brand-color;
    background: no-red(brand-color);
}
```

converted to this:

```css
.foo {
    color: rgb(100, 150, 200);
    background: rgb(0, 150, 200);
}
```

And here are the tasks:

```js
module.exports = function (stylecow) {
    
    // TASK: no-red
    stylecow.addTask({
        filter: {
            type: 'Function',
            name: 'no-red',
        },
        fn: function (fn) {
            fn.getAll({
                type: 'Function',
                name: ['rgb', 'rgba']
            })
            .forEach(function (rgb) {
                //change the first value of the first argument (the red value) to zero
                rgb[0][0].name = 0;
            });
        }
    });

    // TASK: brand-color
    stylecow.addTask({
        filter: {
            type: 'Keyword',
            name: 'brand-color'
        },
        fn: function (keyword) {
            var rgb = stylecow.parse('rgb(100, 150, 200)', 'Function');

            keyword.replaceWith(rgb);
        }
    });
};
```

As you can see, no conflicts occurred. No matter the order of the tasks. When `no-red` function task is executed, the children of the functions are converted, so the `brand-color` is already replaced with the rgb value.

## Define the browser support of the tasks.

There are tasks that provides support of modern css to old browsers, for example, generating polyfills or adding vendor prefixes. It's a good idea to define the browsers and versions this task is executed to. This allows discard the task if the minimal browser requirements is upper.

Let's say, for example, the `box-sizing` property. According with [caniuse, it need vendor prefix](http://caniuse.com/#feat=css3-boxsizing) for firefox <29, chrome < 10, safari < 5.1, ios < 5.1 and android < 4. We can create two tasks, one for `-moz-` vendor prefix and other for `-webkit-` and each task has its own browser support:

```js
module.exports = function (stylecow) {
    
    // -moz- vendor prefix
    stylecow.addTask({
        forBrowsersLowerThan: {
            firefox: 29
        },
        filter: {
            type: 'Declaration',
            name: 'box-sizing',
        },
        fn: function (declaration) {
            declaration.cloneBefore().setVendor('moz');
        }
    });

    // -webkit- vendor prefix
    stylecow.addTask({
        forBrowsersLowerThan: {
            chrome: 10,
            safari: 5.1,
            ios: 5.1,
            android: 4
        },
        filter: {
            type: 'Declaration',
            name: 'box-sizing',
        },
        fn: function (declaration) {
            declaration.cloneBefore().setVendor('webkit');
        }
    });
};
```

Now, if your minimum version support for firefox is 29 or upper, the task for adding `-moz-` won't be executed. In the `-webkit-` task, it will executed if you need support for, at least, one of the browsers defined.

There are the `forBrowsersUppertOrEqualTo` property, that defines the opposite: only will be executed if you don't need support for browsers lower than the defined values. It's used, for example, to remove vendor prefixes or some polyfills that are not necesary.