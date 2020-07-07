The Impresee snippet is a short piece of code written in _Javascript_ that has all the necessary to integrate an e-commerce site with Impresee’s search services. The functionalities it includes are the following:
* A drawing canvas
* Option to upload images from the filesystem or directly from a camera
* A modal window that displays the uploaded image, which allows cropping the picture
* Performing visual searches
* Displaying search results

The snippet works by loading all the code that is necessary to perform the visual searches into the browser. To operate, the snippet will capture the clicks on the buttons that are set to activate each type of visual search.

### Integration

The snippet must be integrated into any view of the online store where Impresee’s visual searches are to be enabled. Generally, it is enough to add the code next to the search bar.
In addition, the buttons that activate each type of search must be added to the site.
An example of how the snippet would look like is shown below:

```
<!-- Impresee code-->
<script type="text/javascript">
    var setup = {
        photo: ["impreseePhoto", "... [appcode for visual search] ..."],
        sketch: ["impreseeSketch", "... [appcode for sketch search] ..."]
    }
    var impresee = document.createElement('script');
    impresee.type = 'text/javascript';
    impresee.async = true;
    impresee.src = ('https:' == document.location.protocol ? 'https://' : 'http://') +
        'api.impresee.com/snippet/v1.0/impresee.js';
    var first = document.getElementsByTagName('script')[0];
    first.parentNode.insertBefore(impresee, first);
</script>
<!-- End Impresee code-->
```

`setup` is a javascript object variable that contains Impresee’s configuration. The properties of this object indicate what kind of search services will be enabled and how the results of the searches will be displayed. 
To enable the search-by-picture service you must include a `photo` property in the `setup` object. The value of the `photo` property must be an array with two values (see the example above): the first one is the class of the `html` element that will trigger the search-by-picture search by asking the end-user to upload a picture. The second value is an `Impresee application id` which will be assigned to you after you make your catalog of products available to us.
To enable the search-by-sketch service you must include a `sketch` property in the `setup` object. Its associated value follows the same structure as the one for the `photo` property.

For example, suppose that you have two buttons as shown below, and you wish to configure both search-by-picture and search-by-sketch.

```
<img class="impreseePhoto" src="img/Foto.svg"/>
<img class="impreseeSketch" src="img/Sketch.svg"/>
```

What you have to do is create the setup object and add both a `photo` and a `sketch` properties, as shown below

```
var setup      = {
                      photo : ["impreseePhoto","photo app-uuid"],
                      sketch: ["impreseeSketch","sketch app-uuid"]
                  }
```

The `setup` variable accepts extra optional properties, these are options that customize how the results will be displayed, how the layout will look, among others:

| Option                  | Description                                                                                                                                                                                                                                                                                                                                       | Type                                  | Default                                                |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|--------------------------------------------------------|
| `hideClass`             | Class of the DOM objects that will be hidden when displaying the results of an Impresee visual search                                                                                                                                                                                                                                             | string                                | null                                                   |
| `hideId`             | Id of the DOM objects that will be hidden when displaying the results of an Impresee visual search                                                                                                                                                                                                                                             | string                                | null                                                   |
| `defaultListType`       | Layout in which the results will be organized.                                                                                                                                                                                                                                                                                                    | `list` or `grid`                      | `grid`                                                 |
| `onlyGrid`              | Force results to be presented in a grid. This option hides the button that allows changing the layout                                                                                                                                                                                                                                             | boolean                               | false                                                  |
| `onlyPhoto`             | Force the page to display only the image of the products from the search results (will not display product name or price). Only affects the grid-like layout.                                                                                                                                                                                     | boolean                               | false                                                  |
| `resultImageFromClient` | Use images from eCommerce's server when displaying the products. When sending a catalog to Impresee, the services compute low-resolution thumbnails for each of the images from the products, by default these thumbnails are used when displaying the search results.                                                                            | boolean                               | false                                                  |
| `impreseeClonePosition` | `jquery`-like selector, that indicates where results will be inserted into. Results will be inserted into the parent of the element described by the selector. Setting this option WON'T hide the elements currently present in the selected area (see `hideClass` option). If this option isn't set the results will be shown in a modal window. | jquery-like selector. E.g.: `.header` | null                                                   |
| `closeOnOutside`        | Close modal when clicking outside of it.                                                                                                                                                                                                                                                                                                          | boolean                               | false                                                  |
| `top`                   | Top margin of any element with the container                                                                                                                                                                                                                                                                                                      | int                                   | 0                                                      |
| `linkEnabled`           | Clicking on a specific result moves the user to the product detail page                                                                                                                                                                                                                                                                                    | boolean                               | true                                                   |
| `openNewTab`            | Clicking on a product from the result list will result will open the product detail page in another tab. Only when linkEnabled is set to true.                                                                                                                                                                                                    | boolean                               | false                                                  |
| `listIcon`              | Url of the icon used to represent the list-layout result ordering                                                                                                                                                                                                                                                                                 | string                                | https://api.impresee.com/snippet/v1.0/img/listIcon.png |
| `gridIcon`              | Url of the icon used to represent the grid-layout result ordering                                                                                                                                                                                                                                                                                 | string                                | https://api.impresee.com/snippet/v1.0/gridIcon.png     |
| `searching`             | Javascript function to call when the search is triggered. By default, it displays a spinner on the screen.                                                                                                                                                                                                                                         | function                              | Impresee’s spinner is used by default                  |
| `searchEnd`             | Javascript function that will be called when the search is resolved.                                                                                                                                                                                                                                                                              | function                              | null                                                   |
| `buttonClass`           | Class of the buttons that appear on the modal. This class will replace any pre-existent class.                                                                                                                                                                                                                                                    | string                                | null                                                   |
| `addToCartButtonClass`           | Class of the button that adds a product to the shopping cart                                                                                                                                                                                                           | string                                | null                                                   |
| `addToCartButtonId`           | Id of the button that adds a product to the shopping cart. This property takes precedence over addToCartButtonClass                                                                                                                                                                                                             | string                                | null                                                   |



Impresee's snippet includes a modal window, that allows end-user to pick and crop images, and to sketch. This window alongside some buttons, include some texts which may be personalized by creating a javascript file and including it before the snippet

```
<script type="text/javascript" src="texts.js"></script>
```

In order to work, this javascript file must contain some variables, which will define the texts to be places in the different parts of the modal and in the buttons:

```
var impreseeTitleSketch         = "Draw what you want" // Title of the modal window when in sketch mode
var impreseeTitlePhoto          = "Search by photo"    // Title of the modal window when in image-crop mode
var impreseeTitleResults        = "Search results"     // Title of the modal window (or of the DOM element) when displaying the search results
var impreseeSearchButton        = "Search"             // Title of the modal window when in sketch mode
var impreseeChangePictureButton = "Change image"       // Change image button text, available in crop-image mode
var impreseeCropAndSearchButton = "Crop and search"    // Crop and search button text, available in crop-image mode
var impreseeEraseButton         = "Erase"              // Clear screen button text, available in sketch mode
var impreseeExitButton          = "Close"              // Close modal/DOM element button text
var impreseeReadMoreButton      = "Read more"          // Go to product details button, available when displaying the search results
var impreseeYourSearchText      = "Your search was performed with this image:"  // Title of the modal/DOM element when displaying the search results
var impreseeSearchAgain         = "Search again"       // Search again section title, available when displaying the search results
var impreseeWithSketchButton    = "By sketch"          // Search again by sketch button text, available when displaying the search results
var impreseeWithPhotoButton     = "By photo"           // Search again by picture button text, available when displaying the search results
var impreseeSearching           = "Searching"          // Title of the modal when triggering a search
var impreseeYouCan              = "You can crop the image with"  // Instruction that appear below the title in a modal in a crop-image mode
```

For any doubt or question, please contact support@impresee.com