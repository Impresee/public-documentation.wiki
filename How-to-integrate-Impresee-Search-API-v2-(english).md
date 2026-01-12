**Previous Steps**

You must install the Impresee app for your platform. We support most popular e-commerce platforms, as well as custom platforms. This app will synchronize your catalog data with Impresee’s servers.

You need an Impresee application `UUID` in order to use Impresee's search. This is a unique code, usually between 30 and 40 characters long, that represents your store. You can obtain this code from the Impresee Dashboard, or you can ask us to provide one for you.


## Search Request message

Impresee's search is a `REST` service that accepts a text query and/or an image query and returns the most relevant products from your store in JSON format. The service can be called by sending a `POST` request to the following URL:

```
https://api.impresee.com/ImpreseeSearch/api/v3/search/text/<your_impresee_application_UUID>
```

Essentially, the message sent to this endpoint is a `JSON` object containing one or more of the following fields:

1. `query_text`: The text string used to search for products.
2. `query_image`: A `JSON` object representing an image search query. It must contain the following field:
       * `image_base64`: The query image encoded in Base64 format.
3. `query_sketch`: A `JSON` object representing a sketch search query. It must contain the following field:
       * `sketch_base64`: The sketch image encoded in Base64 format.

You may combine two or more search parameters in the `JSON` message. In that case, the search will intersect the results, effectively combining text and visual search.

An example of a `JSON` query for searching by text can be seen below:
```
{
    "query_text": "white sneakers" 
}
```

Below is an example of a `JSON` query for visual search:

```
{
    "query_image": {
        "image_base64":
"/9j/4AAQSkZJRgABAQAAAwADAAD/4QCMRXhpZgAATU0AKgAAAAgABQESAAMAAAABAAEAAAEaAAUAAAABAAAASgEbAAUAAAABAAAAUgEoAAMAAAABAAIAAIdpAAQAAAABAAAAWgAAAAAAAAB/AAAAMgAAAH8AAAAyAAOgAQADAAAAAQABAACgAgAEAAAAAQAAAAGgAwAEAAAAAQAAAAEAAAAA/+0AOFBob3Rvc2hvcCAzLjAAOEJJTQQEAAAAAAAAOEJJTQQlAAAAAAAQ1B2M2Y8AsgTpgAmY7PhCfv/AABEIAAEAAQMBIgACEQEDEQH/xAAfAAABBQEBAQEBAQAAAAAAAAAAAQIDBAUGBwgJCgv/xAC1EAACAQMDAgQDBQUEBAAAAX0BAgMABBEFEiExQQYTUWEHInEUMoGRoQgjQrHBFVLR8CQzYnKCCQoWFxgZGiUmJygpKjQ1Njc4OTpDREVGR0hJSlNUVVZXWFlaY2RlZmdoaWpzdHV2d3h5eoOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4eLj5OXm5+jp6vHy8/T19vf4+fr/xAAfAQADAQEBAQEBAQEBAAAAAAAAAQIDBAUGBwgJCgv/xAC1EQACAQIEBAMEBwUEBAABAncAAQIDEQQFITEGEkFRB2FxEyIygQgUQpGhscEJIzNS8BVictEKFiQ04SXxFxgZGiYnKCkqNTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqCg4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2dri4+Tl5ufo6ery8/T19vf4+fr/2wBDABQODxIPDRQSEBIXFRQYHjIhHhwcHj0sLiQySUBMS0dARkVQWnNiUFVtVkVGZIhlbXd7gYKBTmCNl4x9lnN+gXz/2wBDARUXFx4aHjshITt8U0ZTfHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHz/3QAEAAH/2gAMAwEAAhEDEQA/AOMooooA/9k=" 
    }
}
```

## Search Response message

Once the server has finished processing the search, it returns a `JSON` object with the following fields:

* `impresee_version`: API version.
* `status`: Exit status of the search process. A value of `0` means no errors occurred, while `1` indicates that an error occurred.
* `error_message`: Empty if the `status` value is `0`.
* `query_id`: Unique id of the search.
* `total_products`: Total number of products found.
* `page_size`: Size of each results page.
* `total_pages`: Total number of product pages.
* `num_page`: Current page number (starting from 0).
* `query_text`: The query string used to search for products.
* `query_image`: A `JSON` object containing the visual search query:
      * `image_url`: A URL to download and display the query image.
* `products`: A `JSON` array of objects containing the relevant products. The array is ordered by product similarity to the query, meaning the first product is the most similar. Each `JSON` object contains the following fields:
    * `rank`: Position in the results list. A value of `1` indicates that the product is the most similar to the query.
    * `id`: The product ID.
    * `name`: The product name.
    * `image`: URL of the product’s main image.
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
            "price": "923900",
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

# Compressing the search request message

To reduce the size of the request, clients can send a compressed message by following these steps:

1. Add the `Content-Encoding: gzip` header to the request. 
2. Send a `POST` request with the bytes of the `JSON` query message compressed using the `GZip` algorithm.

For visual search, a high-quality query image may take several megabytes and several seconds to upload, without improving the quality of the search results. We recommend resizing the query image and adjusting its quality before encoding it in Base64. The recommended values are:
* Longest side: 480 pixels.
* JPEG quality: 75%.

This should result in a file size between `20KB` and `50KB`.

Additionally, to obtain accurate search results, the object in the image should be cropped and centered before searching. For reference, see Figure 1.

<img src="https://raw.githubusercontent.com/Impresee/public-documentation/master/img/cropped_image.jpg" title="Correct and incorrect inputs" height="150">

_Figure 1: Representation of how an incorrect and correct input looks like_

# Compressing the search response message

Depending on the catalog data, the response message can be several kilobytes in size. To reduce download time, Impresee servers support returning a compressed `JSON` response.

To compress the response message, follow these steps:

1. Request the server to compress the search result by adding an `Accept-Encoding: gzip` header to your search request. Note that the server may choose not to compress the `JSON` if it is too small.

2. When downloading the response, check whether it contains the
`Content-Encoding: gzip` header. If it does, the body has been compressed using the `GZip` algorithm, and you will need to decompress it to read the contents. If the header is not present, the response is in plain text.

