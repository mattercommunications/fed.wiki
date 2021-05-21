* [General](#General)
* [HTML](#HTML)
* [CSS](#CSS)
* [JavaScript](#JavaScript)
* [Accessibility](#Accessibility) 

# General 

## Indentation

Indent by using 2 spaces. 

Don't use tabs or mix tabs and spaces for indentation.

```
<ul>
  <li>Apples</li>
  <li>Oranges</li>
</ul
```

```
.apples {
  color: red;
}
```

## Capitalization

Only use lowercase. 

All code has to be lowercase: This applies to HTML element names, attributes, attribute values (unless text/CDATA), CSS selectors, properties, and property values (with the exception of strings).

## Naming Conventions

Use easily understandable names. It's better to be long and overt than short and confusing. 

## Trailing Whitespace

Remove trailing whitespace.

---

# HTML

## General

Use a new line for every block, list, or table element, and indent every such child element.

```
<table>
  <thead>
    <tr>
      <th>Income</th>
      <th>Taxes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>$5.00</td>
      <td>$4.50</td>
    </tr>
  </tbody>
</table>
```

## Quotation Marks

Use double ("") rather than single quotation marks ('') around attribute values.

---

# CSS

## General

Use meaningful or generic ID and class names.

Instead of presentational or cryptic names, always use ID and class names that reflect the purpose of the element in question, or that are otherwise generic.

```
/* Not recommended: meaningless */
#yee-1901 {}

/* Recommended: specific */
.video {}

/* Recommended: generic */
.text--right {}
```

## BEM

All custom classes should be written using [BEM](http://getbem.com/introduction/) syntax.

## Type Selectors

Avoid qualifying ID and class names with type selectors.

```
/* Not recommended */
div.error {}

/* Recommended */
.error {}
```

## Shorthand Properties

Use shorthand properties where possible.

```
/* Not recommended */
.spaceship {
  background-image: url('./spaceship.png');
  background-position: center;
  background-repeat: no-repeat;
  background-size: contain;
}

/* Recommended */
.spaceship {
  background: center / contain no-repeat url('./spaceship.png');
}
```

## Declaration Order

Alphabetize declarations.

```
background: fuchsia;
border: 1px solid;
border-radius: 4px;
color: black;
text-align: center;
text-indent: 2em;
```

## Indentation

Indent all block content by using 2 spaces.

```
@media screen {
  html {
    background: #fff;
    color: #444;
  }
}
```

## Selector and Declaration Separation

Separate selectors and declarations by new lines.

```
h1,
h2,
h3 {
  font-weight: normal;
  line-height: 1.2;
}
```

## Rule Separation

Separate rules with new lines.

Always put a blank line (two line breaks) between rules. 

```
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```

## Quotation Marks

Use single ('') rather than double ("") quotation marks for attribute selectors and property values.

---

# JavaScript

## Capitalization

Use camelCase for variables and functions and use pascalCase for classes.

```
const isApple = (fruit) => {}

class Fruit {
  constructor() {}
}
```

## Indentation

Indent by using 2 spaces.

```
const isBlue = (color) => { 
  return color === 'blue'
}
```

## Variables

Use ES6 variable declarations, use `const` or `let` instead of `var`.

Only declare one variable per line.

```
// Not recommended
var animal = 'dog'

// Recommended 
const animal = 'cat'

// Recommended
let animal = 'bird'
animal = 'fish'
```

## Functions

Use ES6 arrow functions wherever possible.

```
// Not recommended
function openWindow() {}

// Recommended
const closeWindow = () => {}
```

## Quotation Marks

Use single ('') rather than double ("") quotation marks for string.

# Accessibility

While not always tasked to a FED, we should be aware of [standards and best-practices](https://www.w3.org/TR/WCAG20/) (WCAG A). 