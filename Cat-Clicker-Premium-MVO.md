# Cat Clicker Premium MVO

## Project Requirement

Use the same project requirement as the last section, [Cat Clicker Premium](./Cat-Clicker-Premium.md).

But use different coding pattern.

## What is MVO?

You might ever heard of some design pattern like MVC, MVP or MVVM. MVO is some sort of one of them, but it is used **hypothetically** to help understanding those patterns. Because, essentailly they are all used to achieve the same thing:

- To organize the application source code. (specifically an app with user interfaces)
- To help solving the problem of mixing/confusing code.
- To "seperate concerns" in each interconnected parts of the code.
- To facilitate the adaption of the **changes** of the app.

In practice, when we write an application, this design pattern state that we should divide our code into fundamentally 3 interconnected parts(so called this process, the separation of concerns):

1. The Model (M), an application data
2. The View (V), any representation of information or user interfaces that user sees and interracts with, such as DOMs, forms, button, etc.
3. The Octopus (O), yes octopus, I am not kidding. In comparision with MVC, MVP or MVVM, depending on how finely you can think of this specific part. But, mostly, it does almost the same thing, **providing some separations of concerns between the Model and the View, while still maintaining interconnection**. So, in this context, to generalize these concepts, it is called the Octopus.

I highly recommend this [video](https://youtu.be/AhyrzeU9LGI). It is the best explaination that I have ever heard.

## Approach

Please refer to this commit `bfc6851`. Or live example [here](https://codepen.io/kivvvvv/pen/wLdjdm)

No any changes in the markup and stying are made. Also all functionalities are still the same but it was divided into parts:

1. The Model, contains all the data structure in used.
2. The View(s), I decided to separate the View into 2 entities:

   - The View for a cat navigation bar, for rendering the navigation bar.
   - The View for a cat clicker (the image portion), for rendering the image.

3. The Octopus, initializes The Model and The View and connects them together.

**There is no right or wrong approach**, as long as you have some sort of separations of concerns.

### The Model

- I put the `catDetails` in the model. It serves the same purpose, a blue print for `catClickerDetails`.
- Most likely these parts (which we separated them) will have its own way of initialization, `init`. In this model, it onlys initializes `catClickerDetails` using the `catDetails` as a blue print.

```javascript
const model = {
  // All cat details blueprint
  catDetails: [
    {
      name: "a cat's name",
      alt: "an alternate text describing a cat image",
      url: "a URL to a cat image",
      creditBadge:
        "a credit badge (it is provided in the HTML format, so I keep it as Strings)"
    }
  ],
  // A copy of <catsDetails> above, plus a click <count>,
  // so it is named, <catClickerDetails>.
  catClickerDetails: null,
  init: function() {
    this.catClickerDetails = this.catDetails.map(catDetail => {
      return {
        ...catDetail,
        count: 0
      };
    });
  }
};
```

### The View(s)

I decided to separate the View into 2 parts:

#### 1. The Cat Navigation Bar View

This `catNavbarView` is only responsible for rendering all the navbar items.

- Its initialization, `init`, does 2 things:
  - Make a stored DOM query available for future use, `this.navbarEl`.
  - Render all Navbar items. It makes sense to render all Navbar items in its initialization, because in all cases, we need to show all the cat navigation bar at the beginning of this app.

```javascript
const catNavbarView = {
  init: function() {
    this.navbarEl = document.querySelector(".navbar");
    // Render all Navbar items
    octopus.getCatClickerDetails().forEach(catClickerDetail => {
      const navbarItemEl = document.createElement("li");
      navbarItemEl.textContent = catClickerDetail.name;
      // In each iteration of forEach, we have the access to each item in <catClickerDetails>.
      // It is called <catClickerDetail>.
      // Then, we preserve it in the Closure by passing it to the IFFE,
      // which will later be used by the inner callback when a nav item is clicked.
      navbarItemEl.addEventListener(
        "click",
        (function() {
          return () => {
            catClickerView.render(catClickerDetail);
          };
        })(catClickerDetail)
      );
      this.navbarEl.appendChild(navbarItemEl);
    });
  }
};
```

#### 2. The Cat Clicker View

This `catClickerView` is only responsible for rendering all the selected cat name + image, the click counter and the credit badge.

- Just like the`Model` and `catNavbarView`, it has its own way of initialization:
  - Store DOM queries for future use.
  - Initially, we only render the first item of `octopus.catClickerDetails`. With the help of the Octopus, `octopus` (which will be mentioned next), we get the first item using its method, `getCatClickerDetails()`.
  - Many rendering methods for many group of elements. I decided to keep all rendering methods from the normal version of Cat Clicker Premium. And lastly, `render(catClickerDetail)` method, groups them up.

```javascript
const catClickerView = {
  init: function() {
    this.catNameEl = document.querySelector("#catName");
    this.countEl = document.querySelector("#count");
    this.catImgContainerEl = document.querySelector(".image-container");
    this.catCreditBadgeEl = document.querySelector("#creditBadge");

    // Initially, we render the first item of "catClickerDetails"
    const initialCatClickerDetail = octopus.getCatClickerDetails()[0];
    this.render(initialCatClickerDetail);
  },
  // Render a cat's name and count using the given <catClickerDetail>.
  renderCatHeader: function(catClickerDetail) {
    this.catNameEl.textContent = `${catClickerDetail.name}: `;
    this.countEl.textContent = catClickerDetail.count;
  },
  // Render a cat image, and attach a click event listener using the given <catClickerDetail>.
  renderCatImg: function(catClickerDetail) {
    const catImgEl = document.createElement("img");
    catImgEl.setAttribute("src", catClickerDetail.url);
    catImgEl.setAttribute("alt", catClickerDetail.alt);
    catImgEl.addEventListener("click", () => {
      // This is the only place we make a SIDE EFFECT to the given data, <catClickerDetail>.
      // It has a REFERENCE to the item in the <catClickerDetails>.
      catClickerDetail.count++;
      this.countEl.textContent = catClickerDetail.count;
    });

    this.catImgContainerEl.innerHTML = "";
    this.catImgContainerEl.appendChild(catImgEl);
  },
  // Render a credit badge using the given <catClickerDetail>.
  renderCreditBadge: function(catClickerDetail) {
    this.catCreditBadgeEl.innerHTML = catClickerDetail.creditBadge;
  },
  render: function(catClickerDetail) {
    this.renderCatHeader(catClickerDetail);
    this.renderCatImg(catClickerDetail);
    this.renderCreditBadge(catClickerDetail);
  }
};
```

### The Octopus

A very little cute octopus, positions itself in the middle of the Model and The View(s). It does 2 things:

- Its initialization, `init`, initializes all separated parts.
- Help "separating the concerns" by providing one helpful method, `getCatClickerDetails()`, making the connection between the Model and The View(s).

```javascript
const octopus = {
  init: function() {
    model.init();
    catNavbarView.init();
    catClickerView.init();
  },
  getCatClickerDetails: () => model.catClickerDetails
};
```

Finally, initialize the octopus on load:

```javascript
window.onload = () => {
  octopus.init();
};
```

## The Final Change

What I achived so far, I refactored the code, separated it into 3 interconnected parts. It is now more managable and more adaptable to the future changes.

In the next section, the requirement will change for the last time. Which put our current code right now into the question, how flexible it is. Let's see it [next](https://github.com/kivvvvv/cat-clicker/wiki/Cat-Clicker-Premium-Pro).
