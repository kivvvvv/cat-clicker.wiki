# Cat Clicker 2

## Project Requirement

- Visuals
  - The application should display two cats. Each cat includes the cat's name
  - a picture of the cat
  - text showing the number of clicks
- Interaction
  - The number of clicks should increment when each cat picture is clicked.

## Approach

Please refer to this commit `6505845`. Or live example [here](https://codepen.io/kivvvvv/pen/bPgyjw).

I changed some part of the markup HTML, made it display 2 cats. So as the markup overall look like this:

```html
<figure>
  <header>Brown Tabby Cat: <span id="count1">0</span></header>
  <img id="cat1" />
</figure>
<figure>
  <header>Russian Blue cat: <span id="count2">0</span></header>
  <img id="cat2" />
</figure>
```

Also I added a link credit tag, however it's not the focus here.

Notice that I assigned different `id` to each part that I later need to control.
If there are 2 more cats, I would become tedious to approach it this way; although just for now, it is still manageable.

The main thing to look at here is the use of **Closure**, take a look at this part:

```javascript
const handlerClick = countEl => {
  // A local variable that is only accessible within this scope
  let iCount = 0;

  return () => {
    countEl.textContent = ++iCount;
  };
};

cat1ImgEl.addEventListener("click", handlerClick(count1El));
cat2ImgEl.addEventListener("click", handlerClick(count2El));
```

What I did above are 2 things:

1. I did make a reusable click handler by extracting an inline click handler into a function, `handlerClick`. And made it recieve a count element.
2. I utilized the **Closure** to persist a click count, `iCount`. So, every time the click handler is called, it will **lexically** refer to `iCount`.

You might feel familiar with this pattern. Because it is such a common pattern in React event handler. And this is what it essentially looks like in Vanilla Javascipt.

Proceed to the [next](https://github.com/kivvvvv/cat-clicker/wiki/Cat-Clicker-Premium) section.