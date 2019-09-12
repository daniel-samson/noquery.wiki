## Polyfill
When you need to support older browsers such as IE11 add the following to your html before including noquery
```html
 <!--[if IE]>
   <script crossorigin="anonymous" src="https://polyfill.io/v3/polyfill.min.js?flags=always&features=es6"></script>
  <![endif]-->
```

## Avoid
- fat arrow functions.
- the spread operator (...)
- template literals (use $viewStringLiteral instead)