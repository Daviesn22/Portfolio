# WELCOME TO FRONTEND CLASS
  This will be exploring how to create basic page and how we transcend from basic css to sccss and to tailwind.

## WHAT WE BUILDING

```html
<meta name="viewport" content="width=device-width, initial-scale=10.0" />
<!-- <meta name="viewport" content="width=device-width, initial-scale=10.0, maximum-scale=1.0, user-scalable='no'" /> -->
```

## Concepts

- **Box Model**
  The CSS box model is essentially a box that wraps around every HTML element. It consists of: content, padding, borders and margins.

- **Selectors**
  Selectors, select the html element you want to style. We can divide CSS selectors into five categories:

  1. Basic Selectors:

     - Type

     ```css
     /* call elements by their name */
     p {
     }
     ```

     - Class Selectors:

     ```css
     /* call elements by their name */
     p {
     }
     ```

     - Id Selectors:

     ```css
     /* call elements by their name */
     p {
     }
     ```

  2. Combinator selectors (select elements based on a specific relationship between them)

     - Descendant

     ```css
     /* call elements by their name */
     div p {
     }
     ```

     - Child:

     ```css
     /* call elements by their name */
     div > p {
     }
     ```

     - Adjacent Sibling Selectors:

     ```css
     /* call elements by their name */
     h1 + p {
     }
     ```

     - General Sibling Selectors:

     ```css
     /* call elements by their name */
     h1 ~ p {
     }
     ```

  3. Attribute Selectors

     ```css
     /* call elements by their name */
     input[type="text"] {
     }

     [placeholder="Email"] {
     }
     ```

  4. Pseudo Class - Target Element States and Positions

     - State Based - Elements State

     ```css
     /* call elements by their name */
     a:hover {
     }
     input:focus {
     }
     /* NOT IS A NEGATION PSEUDO CLASS */
     a:not(.link):hover {
     }
     div:not(:first-child).join {
     }
     ```

     - Structural: Element Position

     ```css
     /* call elements by their name */
     div:first-child {
     }
     div:last-child {
     }
     div:nth-child(2) {
     }
     ```

  5. Pseudo Element - Targets Part of an element

     - Content Insertion

     ```css
     /* call elements by their name */
     p::before {
       content: "👉 ";
     }
     p::after {
       content: " ✔";
     }
     ```

     - Text Styling

     ```css
     /* call elements by their name */
     p::first-line {
       content: "👉 ";
     }
     p::first-letter {
       content: " ✔";
     }
     ```

  6. Universal Element \*
  7. Grouping Element h1, h2, h3 {}

- **Specificity**
  CSS Specificity determines which CSS rule wins when multiple rules target the same element.
  | Selector Type | Points |
  | ------------- | ----------------------- |
  | Universal selector (`*`) | 0,0,0 |
  | Element/tag selector (`div`) | 0,0,1 |
  | Class/attribute/pseudo-class (`.class`, `[type]`, `:hover`) | 0,1,0 |
  | ID selector (`#id`) | 1,0,0 |
  | Inline style (`style=""`) | 1,0,0,0 _(very strong)_ |
  | `!important` | Overrides specificity, but should be used **sparingly** |

  ```css
  /* Specificity: 0,0,1 (element) */
  div {
    color: blue;
  }

  /* Specificity: 0,1,0 (class) */
  .myDiv {
    color: red;
  }

  /* Specificity: 1,0,0 (ID) */
  #main {
    color: green;
  }
  ```


```html
/_ Inline style (strongest) _/
<div id="main" class="myDiv" style="color: orange;"></div>
```
