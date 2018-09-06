Impresee’s snippet is a short piece of code written in _Javascript_ that has all the necessary to integrate an e-commerce site with Impresee’s search services. The functionalities it includes are the following:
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
        photo: ["impreseePhoto", "63123e73a-c570-4038-8f14-c85ccbb3cbfa"],
        sketch: ["impreseeSketch", "9d43284ca-227e-4ad4-9984-1e8c50be1367"]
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

For example, suppose that you have to buttons as shown below, and you wish to configure both search-by-picture and search-by-sketch.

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
