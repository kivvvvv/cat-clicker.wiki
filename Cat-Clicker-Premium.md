# Cat Clicker Premium

## Project Requirement

- Visuals
  - The application should display:
    - a list of at least 5 cats, listed by name
    - an area to display the selected cat
  - In the cat display area, the following should be displayed
    - the cat's name
    - a picture of the cat
    - text showing the number of clicks
- Interaction
  - When a cat name is clicked in the list, the cat display area should update to show the data for the selected cat.
  - The number of clicks in the cat area should be unique to each cat, and should increment when the cat's picture is clicked.

## Approach

Please refer to this commit `ccb32aa`. Or live example [here](https://codepen.io/kivvvvv/pen/MMpqdK)

These are a summary of all changes that I made which visually affect the app. (However, they are not the main focus here):

- I removed all static contents. All contents will be generated on loading by the JavaScript.
- Some CSS style is changed semantically, due to the change in the markup.
- I used both `id` and CSS `classname` as I see fit, to tag all target elements which I will later work with.

The overview HTML looks like this:

```html
<body>
  <h1>Cat Clicker</h1>
  <nav>
    <ul class="navbar"></ul>
  </nav>
  <main>
    <figure>
      <header>
        <span id="catName"></span>
        <span id="count"></span>
      </header>
      <div class="image-container"></div>
      <div id="creditBadge"></div>
    </figure>
  </main>
</body>
```

Here comes the main attention. Many changes are made to the JavaScript we used compare to an earlier _Cat Clicker 2#_. Since there will be too many lines to show here. **Please refer to a commit or a live example**. But anyway, to be clear of what I did, I will dissect them in parts here:

1. I stored all DOM that I will use in these variables:

```javascript
const navbarEl = document.querySelector(".navbar");
const catNameEl = document.querySelector("#catName");
const countEl = document.querySelector("#count");
const catImgContainerEl = document.querySelector(".image-container");
const catCreditBadgeEl = document.querySelector("#creditBadge");
```

2. I made an array of objects that contains all the information needed to generate all cats pictures and cat lists. This array will be used as a blueprint for the next array object:

```javascript
// All cat details blueprint
const catDetails = [
  {
    name: "a cat's name",
    alt: "an alternate text describing a cat image",
    url: "a URL to a cat image",
    creditBadge:
      "a credit badge (it is provided in the HTML format, so I keep it as Strings)"
  }
];
```

3. I made an another which contains all the information from the previous mentioned array, `catDetails`. But in addition I added one another property to the object, which is a click `count`. I called it `catClickerDetails`

**The purpose of this array is to be later consumed and maniputed for all the operations without affecting the original.**

```javascript
const catClickerDetails = catDetails.map(catDetail => {
  return {
    ...catDetail,
    count: 0
  };
});
```

4. A function is created specifically **for rendering all navigation bar items**, so called `renderNavbarItem`. One thing to note here is, I still did utilize the Closure as following:

- in each iteration of `forEach` we get an access to an element inside `catClickerDetails` array, which is all the cat detail for this iteration.
- then I persisted it by passing it to the IFFE which only acts as a wrapper + closure around the underlying click event handler
- when the click handler is fired, it will get access to the correct `catClickerDetails`, which then will be used to render more elements to show.

```javascript
const renderNavbarItem = () => {
  catClickerDetails.forEach(catClickerDetail => {
    const navbarItemEl = document.createElement("li");
    navbarItemEl.textContent = catClickerDetail.name;
    // In each iteration of forEach, we have the access to each "cat clicker detail".
    // then, we preserve it in the Closure, as we pass it to the IFFE,
    // which will later be used by the inner callback when a nav item is clicked.
    navbarItemEl.addEventListener(
      "click",
      (function() {
        return () => {
          renderCatHeader(catClickerDetail);
          renderCatImg(catClickerDetail);
          renderCreditBadge(catClickerDetail);
        };
      })(catClickerDetail)
    );

    navbarEl.appendChild(navbarItemEl);
  });
};
```

5. A function is created specifically **for rendering a cat name in the header**.:

```javascript
const renderCatHeader = catClickerDetail => {
  catNameEl.textContent = `${catClickerDetail.name}: `;
  countEl.textContent = catClickerDetail.count;
};
```

6. A function is created specifically **for rendering a cat image**. This is **the only function** in this app **that creates a side effect** for a given input. Specifically, this line `catClickerDetail.count++`, when the image get clicked, increases the `count`. So, this is why I created a copy of `catDetails`, which is `catClickerDetails`; to be consumed and manipulated later in the process without making an unintentional side effect to the real data:

```javascript
const renderCatImg = catClickerDetail => {
  const catImgEl = document.createElement("img");
  catImgEl.setAttribute("src", catClickerDetail.url);
  catImgEl.setAttribute("alt", catClickerDetail.alt);
  catImgEl.addEventListener("click", () => {
    // This is the only place we make a SIDE EFFECT to the given data, <catClickerDetail>.
    // It has a REFERENCE to the each "cat clicker detail" in the <catClickerDetails>,
    // which we can directly use.
    catClickerDetail.count++;
    countEl.textContent = catClickerDetail.count;
  });

  catImgContainerEl.innerHTML = "";
  catImgContainerEl.appendChild(catImgEl);
};
```

7. A function is created specifically **for rendering a credit badge**:

```javascript
const renderCreditBadge = catClickerDetail => {
  catCreditBadgeEl.innerHTML = catClickerDetail.creditBadge;
};
```

8. Finally, I call those fuctions (from 4-7), only when all resources in the DOM have finished loading:

```javascript
window.onload = () => {
  renderNavbarItem();

  // Initially, we render the first "cat clicker detail"
  const initialCatClickerDetail = catClickerDetails[0];
  renderCatHeader(initialCatClickerDetail);
  renderCatImg(initialCatClickerDetail);
  renderCreditBadge(initialCatClickerDetail);
};
```
## Pre-Introduction to the MVO
Talking about the approach. At this point, the current scale of this app, is still __manageable__. However, we have to realize the fact that **things always change**, meaning that the app might grows or changes, and so as its complexity. Hence, we developer, needs to build the app in such a way that it is going to be adaptive to reflect to those __changes__. But in this current approach, it will only get messier if we try to adjust to the changes; it is not a sustainable approach.

So, it is about time, we need to use some pattern which is more scalable and flexible. And that, is the direct we are going [next](https://github.com/kivvvvv/cat-clicker/wiki/Cat-Clicker-Premium-MVO).