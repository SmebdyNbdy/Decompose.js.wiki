## Welcome to the Decompose.js wiki!

***

### Intro

Imported (using native es modules) as a single object, decompose is powerful enough to create fully featured web apps _(TODO: add demo)_.

Features:

1. Single-file components, templates defined using template literals;
2. Scoped style for components, meaning much less classes on elements;
3. CSS is defined in templates as well, allowing the use of global app variables in stylesheets, yielding cleaner CSS code (e.g. less `var(--name)`);
4. Extended CSS syntax, featuring nested rules, etc;
5. Async imports of components and logic;
6. Callbacks and observers API;
7. State management;
8. Router allowing no-page-refresh navigation;
9. Allows directly binding an element in template literal to an app variable – liberates you of using ids, querySelectors, etc;
10. Insert other components anywhere in the template literal using simple syntax;
11. The framework lacks over-bloated virtual DOM, but however is still able to update only the parts of the page that changed (using just plain WebAPI);
12. Implementation of modern, but widely supported ES features, lacks dependencies;
13. Quite small and lightweight: minified module file is currently ~5-6kB;
14. Allows extensions;

***

### Usage

A simple component can be created just like that:

```
de.compose`
    <a href="${'href'}" class="${'className'}">
        <svg @targ@ class="spriteIcon">
            <use href="http://alexs-macbook-pro.local:5757/icon.svg#tabler-${'icon'}"></use>
        </svg>
   </a>`
({
    name: "icon",
    callbacks: {
        hide: function() {
            this.elements.targ.style.display = "none";
            this.observables.isHidden = true;
        }
    },
    observables: {
        isHidden: false,
    },
    style:
        `a {
            text-decoration: none
            & > svg {
                height: 24px
                width: 24px
            }
        }`,
});
```

**MORE DOCS COMING SOON**