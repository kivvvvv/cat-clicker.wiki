# Cat Clicker Premium Pro

This is the last change to the Cat Clicker. It is called Cat Clicker Premium **Pro**.

## Project Requirement

- Visuals
  - The application should display
    - a list of cats by name
    - an area to display the selected cat
    - **an admin button**
    - **an admin area with inputs for changing the cat's name, url, and number of clicks (hidden by default)**
  - In the cat display area, the following should be displayed
    - the cat's name
    - a picture of the cat
    - text showing the number of clicks
- Interaction
  - When a cat name is clicked in the list, the cat display area should update to show the data for the selected cat.
  - The number of clicks in the cat area should be unique to each cat, and should increment when the cat's picture is clicked.
  - **When the admin button is clicked, the admin area should appear with the inputs filled in for the currently-selected cat.**
  - **When the cancel button in the admin area is pressed, the admin area disappears.**
  - **When the save button in the admin area is pressed, the currently-selected cat's values update with the values in the admin area, and the admin area disappears.**

## Approach

Please refer to this commit `e883eb0`. Or live example [here](https://codepen.io/kivvvvv/pen/ZdyEar)

Some changes are made to the markup and styling. The summary as follows:

- Added a backdrop, which acts as a layer between a modal form and the actual app.
- Added a modal, which will be shown when an _admin area_ button is clicked. Inside this modal, there is a form, it is called _admin area_ form, which displays all current information of the current displayed cat, which can also be edited.

Next, let's see the changes in Javscript:

### The Model

The only change in the modal is this new property, `currentCatDetail`. It is used to track the current cat detail, so as its name. It will be updated later along the process to **reflex the most updated cat detail**:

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
  currentCatDetail: null,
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

### The Views

Two views are created according to this new requirement:

1. The `viewAdminArea`: responsible for rendering an _admin area_ form modal that contains the current cat detail.
2. The `viewAdminAreaForm`: responsible for rendering showing/hiding of both a backdrop and a modal.

#### viewAdminArea

- Its initialization, `init()`, does 2 things:
  - Make a stored DOM query available for future use.
  - Bind event listeners to all elements that are used to control behaviors(showing/hiding) of a backdrop and a form modal.

Notice that the `showAdminArea()` method sequentially call a render method on the `viewAdminAreaForm` view, which will me mentioned next:

```javascript
const viewAdminArea = {
  init: function() {
    this.openAdminAreaButtonEl = document.querySelector("#openAdminAreaButton");
    this.cancelAdminAreaButtonEl = document.querySelector("#cancelButton");
    this.backdropEl = document.querySelector(".backdrop");
    this.modalEl = document.querySelector(".modal");

    this.openAdminAreaButtonEl.addEventListener("click", () => {
      this.showAdminArea();
    });
    this.backdropEl.addEventListener("click", () => {
      this.hideAdminArea();
    });
    this.cancelAdminAreaButtonEl.addEventListener("click", e => {
      e.preventDefault();
      this.hideAdminArea();
    });
  },
  showAdminArea: function() {
    this.backdropEl.style.display = "block";
    this.modalEl.style.display = "block";
    viewAdminAreaForm.render();
  },
  hideAdminArea: function() {
    this.backdropEl.style.display = "none";
    this.modalEl.style.display = "none";
  }
};
```

#### viewAdminAreaForm

- Its initialization, `init`, does 2 things:
  - Make a stored DOM query available for future use.
  - Bind event listeners to an _admin area_ form element, which listens for the `submit` event.
- Its `render()` method is used to render an _admin area_ form.

Through the octopus, it provides `getCurrentCatDetail()` method, so this view can get the access to the`catClickerDetails` property on the Model for rendering a form with the most current cat detail:

```javascript
const viewAdminAreaForm = {
  init: function() {
    this.formAdminArea = document.querySelector("#formAdminArea");
    this.inputCatName = document.querySelector("#inputCatName");
    this.inputCatAltText = document.querySelector("#inputCatAltText");
    this.inputCatUrl = document.querySelector("#inputCatUrl");
    this.inputCatCreditBadge = document.querySelector("#inputCatCreditBadge");
    this.inputClickCount = document.querySelector("#inputClickCount");

    this.formAdminArea.addEventListener("submit", function(e) {
      e.preventDefault();
      octopus.editCurrentCatDetail({
        name: this.inputCatName.value,
        alt: this.inputCatAltText.value,
        url: this.inputCatUrl.value,
        creditBadge: this.inputCatCreditBadge.value,
        count: this.inputClickCount.value
      });

      viewAdminArea.hideAdminArea();
      catClickerView.render(octopus.getCurrentCatDetail());
      catNavbarView.init();
    });
  },
  render: function() {
    const currentCatDetail = octopus.getCurrentCatDetail();
    this.inputCatName.value = currentCatDetail.name;
    this.inputCatAltText.value = currentCatDetail.alt;
    this.inputCatUrl.value = currentCatDetail.url;
    this.inputCatCreditBadge.value = currentCatDetail.creditBadge;
    this.inputClickCount.value = currentCatDetail.count;
  }
};
```

Also, some small addition changes to the `catNavbarView` and `catClickerView`

#### catNavbarView

- Inside `init()`, clears all HTML (`this.navbarEl.innerHTML = ""`) before rendering any navbar items. This change makes `init` reusable as it can be called later for re-rendering the navbar items to reflex the change after editing a `catClickerDetails` in the model.
- Inside each navbar item, it uses the Octopus's method, `setCurrentCatDetail`, which when it is clicked, updates the `currentCatDetail` in the model.

```javascript
const catNavbarView = {
  init: function() {
    this.navbarEl = document.querySelector(".navbar");
    this.navbarEl.innerHTML = "";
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
            octopus.setCurrentCatDetail(catClickerDetail);
          };
        })(catClickerDetail)
      );
      this.navbarEl.appendChild(navbarItemEl);
    });
  }
};
```

#### catClickerView

- Inside `init()`, the Octopus's method is used, `setCurrentCatDetail`, to set the `currentCatDetail` in the model, when this view initially render:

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
      octopus.setCurrentCatDetail(initialCatClickerDetail);
    },
/*
  ...
*/
```

### The Octopus

- More parts to be initialized, `viewAdminAreaForm.init()` and `viewAdminArea.init()`.
- Provides getting,setting and editing of the `modal.catClickerDetails` to other views.

```javascript
const octopus = {
  init: function() {
    model.init();
    catNavbarView.init();
    catClickerView.init();
    viewAdminAreaForm.init();
    viewAdminArea.init();
  },
  getCatClickerDetails: () => model.catClickerDetails,
  setCurrentCatDetail: currentCatDetail =>
    (model.currentCatDetail = currentCatDetail),
  getCurrentCatDetail: () => model.currentCatDetail,
  editCurrentCatDetail: function({ name, alt, url, creditBadge, count }) {
    // The <getCurrentCatDetail()> method returns an object that has a reference-
    // to the original <catClickerDetails>.
    // So any changes be made to this object, will reflex the original.
    const currentCatDetail = this.getCurrentCatDetail();
    currentCatDetail.name = name;
    currentCatDetail.alt = alt;
    currentCatDetail.url = url;
    currentCatDetail.creditBadge = creditBadge;
    currentCatDetail.count = count;

    this.setCurrentCatDetail(currentCatDetail);
  }
};
```

## Final Word

When we organize a code base in such a way that:

- Promote the separation of concerns
- Increase flexibility

When it needs to adapt to any change, it will likely to be a minimal change and much easier to introduce a new functionality.

Although, this pattern, MVO, is use as a hypothetical example, to help understanding about a more complex pattern such as MVC, MVP, MVVM, etc. However, there are still many ways to organize the code, many patterns and organizational frameworks to be explored. Hopefully, this series will be your starting point to learn more patterns in the future.
