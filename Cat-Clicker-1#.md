# Cat Clicker 1#

## Project Requirement
- Visuals
  - The application should display a picture of a cat and a number of clicks.
  - The specifics of the layout do not matter, so style it however you'd like.
- Interaction
  - The number of clicks should increment when the cat picture is clicked.

## Approach
Please refer to this commit `668f926`. Or live example [here](https://codepen.io/kivvvvv/pen/OeWqNp).

Except all the markup and styling. There are 2 things worth mentioning:
````javascript
// IFFE is used to scope/contain all variables
(function() {
  // The DOM queries are stored in vairables for readability reason
  // So that, we can name them
  const catImgEl = document.querySelector("#cat");
  const countEl = document.querySelector("#count");

  let iCount = 0;

  catImgEl.addEventListener("click", () => {
    countEl.textContent = ++iCount;
  });
})();

````
1. The use of IFFE, is not pollute the global variable by scoping/containing all variables inside to a function. Although, I didn't use `var` keyword, but it is still a good practice.
2. The `const` keyword is used intentionally for those DOM caching which I will __not reassign__ them.

Proceed to the [next](https://github.com/kivvvvv/cat-clicker/wiki/Cat-Clicker-2%23) section.