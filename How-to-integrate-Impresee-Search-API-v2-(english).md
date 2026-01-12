**Previous Steps**

You have to install the Impresee app for your platform. We support most popular e-commerce platforms as well as any custom platform. This app will synchronize your catalog data with Impresee's servers.

You need an Impresee application `UUID` in order to use Impresee's search. This is a unique code, usually between 30 and 40 characters long, that represents your store. You can get this code from Impresee Dashboard or you can ask us to give one for you.


## Search Request

Impresee's search is a `REST` service that takes a text and/or a query image and returns the most relevant products from your store in a JSON format. The service can be called by sending a `POST` request to the URL: 

```
https://api.impresee.com/ImpreseeSearch/api/v3/search/text/<your_impresee_application_UUID>
```

Essentially, the message sent to this endpoint is a `JSON` one of these parameters:

1. `query_text`: The query string to search in products.
2. `query_image`: A `JSON` object with the query for image search, it must contain the following field:
       * `image_base64`: Query image encoded in base64 format.
3. `query_sketch`: A `JSON` object with the query for sketch search, it must contain the following field:
       * `sketch_base64`: Query image encoded in base64 format.

You can include two or more search parameters in `JSON` message and the search with intersect all the results, effectively combining text and visual search.

An example of this JSON for query by text can be seen below:
```
{
    "query_text": "white sneakers" 
}
```

An example of query JSON for visual search:

```
{
    "query_image": {
        "image_base64":
"/9j/4AAQSkZJRgABAQAAAwADAAD/4QCMRXhpZgAATU0AKgAAAAgABQESAAMAAAABAAEAAAEaAAUAAAABAAAASgEbAAUAAAABAAAAUgEoAAMAAAABAAIAAIdpAAQAAAABAAAAWgAAAAAAAAB/AAAAMgAAAH8AAAAyAAOgAQADAAAAAQABAACgAgAEAAAAAQAAAAGgAwAEAAAAAQAAAAEAAAAA/+0AOFBob3Rvc2hvcCAzLjAAOEJJTQQEAAAAAAAAOEJJTQQlAAAAAAAQ1B2M2Y8AsgTpgAmY7PhCfv/AABEIAAEAAQMBIgACEQEDEQH/xAAfAAABBQEBAQEBAQAAAAAAAAAAAQIDBAUGBwgJCgv/xAC1EAACAQMDAgQDBQUEBAAAAX0BAgMABBEFEiExQQYTUWEHInEUMoGRoQgjQrHBFVLR8CQzYnKCCQoWFxgZGiUmJygpKjQ1Njc4OTpDREVGR0hJSlNUVVZXWFlaY2RlZmdoaWpzdHV2d3h5eoOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4eLj5OXm5+jp6vHy8/T19vf4+fr/xAAfAQADAQEBAQEBAQEBAAAAAAAAAQIDBAUGBwgJCgv/xAC1EQACAQIEBAMEBwUEBAABAncAAQIDEQQFITEGEkFRB2FxEyIygQgUQpGhscEJIzNS8BVictEKFiQ04SXxFxgZGiYnKCkqNTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqCg4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2dri4+Tl5ufo6ery8/T19vf4+fr/2wBDABQODxIPDRQSEBIXFRQYHjIhHhwcHj0sLiQySUBMS0dARkVQWnNiUFVtVkVGZIhlbXd7gYKBTmCNl4x9lnN+gXz/2wBDARUXFx4aHjshITt8U0ZTfHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHz/3QAEAAH/2gAMAwEAAhEDEQA/AOMooooA/9k=" 
        }
    }
}
```

## Response

Once the server has finished the search process it will return a `JSON` with the following fields:

* `impresee_version`: API version.
* `status`: Exit status of the search process. 0 means that there were no errors, while 1 indicates that an error occurred. 
* `error_message`: Empty if status value is 0.
* `query_id`: Unique id of the search.
* `total_products`: Total number of products found.
* `page_size`: Size of each results page.
* `total_pages`: Total number of product pages.
* `num_page`: Current page number (starting from 0).
* `query_text`: The query string used to search products.
* `query_image`: A `JSON` object with the visual search query:
      * `image_url`: A URL to download the show the query image.
* `products`: A `JSON` array of objects, containing the relevant products. The array is ordered by the product's similarity to the query, meaning that the first product is the most similar. Each `JSON` object contains this fields:
    * `rank`: Position in the result list. A value of 1 indicates that product is the most similar to the query.
    * `id`: The ID of the product.
    * `name`: The name of the product.
    * `image`: URL of the main image of the product.
    * `url`: URL that registers the click and then redirects to the product page.

Figure 3 shows an example of a search result. 

```
{
    "status": 0,
    "impresee_version": 3,
    "query_id":"9Zqdx23525fxFjRIe:dT2d8685:ju9dR:0001",
    "query_image": {
        "image_url": "https://api.impresee.com/MediaServer/....jpg"
    }
    "total_products": 34,
    "total_pages": 3,
    "page_size": 16,
    "num_page": 0,
    "products": [
        {
            "rank": 1,
            "id": "SED123",
            "name": "Aire Acondicionado MMT09CDBWCCC8 convencional 9000 BTUs 220 v".
            "description": "Aire Acondicionado MMT09CDBWCCC8 convencional 9000 BTUs 220 v".
            "image": "https://api.impresee.com/MediaServer/b/.../p.jpg",
            "url": "https://api.impresee.com/MediaServer/g/.../product",
            "price": "923900"
            "brand": "MABE"
        },
        {
            "rank": 2,
            "id": "SED124",
            "name": "Aire Acondicionado MMT12CDBWCCCE8 convencional 12000 BTUs 220 v",
            "description": "Aire Acondicionado MMT12CDBWCCCE8 convencional 12000 BTUs 220 v",
            "image": "https://api.impresee.com/MediaServer/b/.../p.jpg",
            "url": "https://api.impresee.com/MediaServer/g/.../product",
            "price": "987900",
            "brand": "MABE"
        },
        ... up to 100 products ...
    ]
}
```

# Compressing the request message

In order to reduce the size of the request, clients can send a compressed message by following this steps:

1. Add the `Content-Encoding: gzip` header to the request. 
2. POST to the service the bytes of the `JSON` query message compressed by `GZip` algorithm.

In the case of visual search, a query image with high quality may take several megabytes. Usually, these HQ images can take too long to upload, without bringing any advantage in terms of the quality of the search results. We recommend resizing the image and changing its quality before encoding it to base64. The recommended values are:
* Longest side of 480 pixels.
* JPEG quality of 75%.

This should result in a filesize between `20KB` to `50KB`.

To obtain good search results the object that is being looked for must be in the center of the image. For a reference see Figure 1. 

<img src="https://raw.githubusercontent.com/Impresee/public-documentation/master/img/cropped_image.jpg" title="Correct and incorrect inputs" height="150">

_Figure 1: Representation of how an incorrect and correct input looks like_

Note that this means that images should be **cropped** before searching, so that they mostly consider the object of interest.


# Compressing the response message

Depending on catalog data, the search results message returned by the service can be up to 50 KB or more. In order to reduce the time it takes to download the response, Impresee servers support returning a compressed `JSON`.

To compressed the response message you can follow this steps:

1. Ask the server to compress the search result by adding an `Accept-Encoding: gzip` header to the search request. Note that the server may decide not to compress the `JSON` if it is too small.

2. Download the response message from the server and check whether it contains the 
`Content-Encoding: gzip` header or not. If it does, the body has been compressed with the `GZip` algorithm and you need to uncompress it in order to read it. If it does not contain the header, then the result is in plain text.

