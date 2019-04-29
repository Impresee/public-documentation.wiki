**Previous Steps**
* Obtain an Impresee application `UUID`, this is a string with 36 characters that looks like this: `de7926d6-b560-4db1-b3d1-dbd9e2e8a0d3`. This code can be generated in the Impresee Console, or you can ask us to generate one for you.
* Get an `jpg` image of the product you are looking for (for more details see [image recommendations](#image-recommendations) section).

## Request
Impresee's image based search service is a `REST` service that takes an Impresee application `UUID` and a query image to search inside a one or more catalogs. The service is call by performing a `POST` request to: 

`https://api.impresee.com/ImpreseeSearch/api/v2/search/products/<your impresee application UUID>`
<br>

The body of this request is a `JSON` with two parameters:

1. `search_image_base64`: Query image encoded in base64 format.
2  `search_text`: Text query (used to search using both image and text) [Optional]

An example of this JSON can be seen below

```
{
    "search_text": "Boots",
    "search_image_base64":
"/9j/4AAQSkZJRgABAQAAAwADAAD/4QCMRXhpZgAATU0AKgAAAAgABQESAAMAAAABAAEAAAEaAAUAAAABAAAASgEbAAUAAAABAAAAUgEoAAMAAAABAAIAAIdpAAQAAAABAAAAWgAAAAAAAAB/AAAAMgAAAH8AAAAyAAOgAQADAAAAAQABAACgAgAEAAAAAQAAAAGgAwAEAAAAAQAAAAEAAAAA/+0AOFBob3Rvc2hvcCAzLjAAOEJJTQQEAAAAAAAAOEJJTQQlAAAAAAAQ1B2M2Y8AsgTpgAmY7PhCfv/AABEIAAEAAQMBIgACEQEDEQH/xAAfAAABBQEBAQEBAQAAAAAAAAAAAQIDBAUGBwgJCgv/xAC1EAACAQMDAgQDBQUEBAAAAX0BAgMABBEFEiExQQYTUWEHInEUMoGRoQgjQrHBFVLR8CQzYnKCCQoWFxgZGiUmJygpKjQ1Njc4OTpDREVGR0hJSlNUVVZXWFlaY2RlZmdoaWpzdHV2d3h5eoOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4eLj5OXm5+jp6vHy8/T19vf4+fr/xAAfAQADAQEBAQEBAQEBAAAAAAAAAQIDBAUGBwgJCgv/xAC1EQACAQIEBAMEBwUEBAABAncAAQIDEQQFITEGEkFRB2FxEyIygQgUQpGhscEJIzNS8BVictEKFiQ04SXxFxgZGiYnKCkqNTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqCg4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2dri4+Tl5ufo6ery8/T19vf4+fr/2wBDABQODxIPDRQSEBIXFRQYHjIhHhwcHj0sLiQySUBMS0dARkVQWnNiUFVtVkVGZIhlbXd7gYKBTmCNl4x9lnN+gXz/2wBDARUXFx4aHjshITt8U0ZTfHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHz/3QAEAAH/2gAMAwEAAhEDEQA/AOMooooA/9k=" 
}
```
**Remember: To perform a visual search you DO NOT need to include the `search_text` unless you really want to search using both image and text**

To reduce the size of the request’s body, Impresee servers supports requests with compressed bodies (we highly recommend using the supported compression). Clients can notifiy Impresee's servers that they are sending a compressed `JSON` by performing the following steps:
1. Compress the `JSON` by using the `GZip` algorithm.
2. Add the `Content-Encoding: gzip` header to the request. By doing this the server will decompress the body of the request before processing it.

Note that **compressing the search message is critical for obtaining good upload times**.


## Image Recommendations
To obtain both good search results and good upload times, there are two considerations that need to be taken:
1. Size and quality of the image: Big images with high quality tend to have large filesizes (we are talking about megabytes). Uploading images of these characteristics can take too long, without bringing any advantage in terms of the quality of the search results.\
We recommend resizing the image and changing its quality before encoding it to base64. The recommended values are:
* Longest side of 480 pixels.
* Quality of 75%.

This should result in a filesize close to `50KB.`

2. The object in the query image must be centered: To obtain good search results the object that is being looked for must be in the center of the image. For a reference see Figure 1. 
![Corrent and incorrect inputs](https://raw.githubusercontent.com/Impresee/public-documentation/master/img/cropped_image.jpg)

_Figure 1: Representation of how an incorrect and correct input looks like_

Note that this means that images should be **cropped** before searching, so that they mostly consider the object of interest.

## Response

Once the server has finished performing the search process it will return a `JSON`, which has the following fields:
* `impresee_version`: API version
* `status`: Exit status of the search process. 0 means that there were no errors, while 1 indicates that an error occurred. 
* `error_message`: Empty if status value is 0.
* `query_url`: URL where the query can be found.
* `search_uid`: Unique id of the search.
* `query_text`: Text used to search

* `products`: Array of products which images appear similar to the query. The array is ordered by the product's similarity to the query, meaning that the first product is the most similar. Each product has five fields:
  * `rank`: Position in the result list. A value of 1 indicates that product is the most similar to the query.
  * `product_url`: URL of the product inside the e-commerce site.
  * `product_image`: URL of the main image of the product
  * `product_texts`: List of product texts objects. Each of them has two fields:
     * `code`: Code of the associated text
     * `value`: Value associated to the code, which is specific to the product itself
  * `product_categories`: List of categories which the product belongs to. Each category is an object with one field:
     * `code`: Category code.
  * `texts_codes`: A list of objects that map each text code to a  readable string. Each object has two fields:
     * `code`: A text code
     * `name`: String associated to that text code
  * `categories_codes`: A list of objects that map each category code to a  readable string. Each object has two fields:
     * `code`: A category code
     * `name`: String associated to that category code
Figure 3 shows an example of a search result. Now, note that  the size of this kind of `JSON` can be around 50KB. To reduce the time it takes the client to download the response, Impresee servers support sending a compressed `JSON` as a response. To ask the server to send a compressed response the following must be done:
1. Ask the server to compress the search result by adding an `Accept-Encoding: gzip` header to the search request. Note that the server may decide not to compress the `JSON` if it is too small.
2. Receive the response from the server and verify it it contains a 
`Content-Encoding: gzip` header. If it does it means that the body has been compressed using the `GZip` algorithm.
3. Decompress the body and parse the `JSON`.

```
{
    "status": 0,
    "impresee_version": 2,
    "search_uid": "jv2qv6qqse9gh1n1",
    "query_text": "",
    "query_url": "https://api.impresee.com/MediaServer/w/jv2qv6qqse9gh1n1/52201772-05bf-11e8-86ef-0b7469131d3c/q.jpg",
    "products": [
        {
            "rank": 1,
            "product_url": "https://api.impresee.com/MediaServer/g/jv2qv6qqse9gh1n1/1/52201772-05bf-11e8-86ef-0b7469131d3c/product",
            "product_image": "https://api.impresee.com/MediaServer/b/jv2qv6qqse9gh1n1/1/52201772-05bf-11e8-86ef-0b7469131d3c/p.jpg",
            "product_texts": [
                {
                    "code": "title",
                    "value": "Aire Acondicionado MMT09CDBWCCC8 convencional  9000 BTUs 220 v"
                },
                {
                    "code": "description",
                    "value": "Aire Acondicionado MMT09CDBWCCC8 convencional  9000 BTUs 220 v"
                },
                {
                    "code": "price",
                    "value": "923900"
                },
                {
                    "code": "from_price",
                    "value": "923900"
                },
                {
                    "code": "brand",
                    "value": "MABE"
                }
            ],
            "product_categories": [
                {
                    "code": "Hogar/Electrodomesticos/Climatizacion"
                }
            ]
        },
        {
            "rank": 2,
            "product_url": "https://api.impresee.com/MediaServer/g/jv2qv6qqse9gh1n1/2/52201772-05bf-11e8-86ef-0b7469131d3c/product",
            "product_image": "https://api.impresee.com/MediaServer/b/jv2qv6qqse9gh1n1/2/52201772-05bf-11e8-86ef-0b7469131d3c/p.jpg",
            "product_texts": [
                {
                    "code": "title",
                    "value": "Aire Acondicionado MMT12CDBWCCCE8 convencional 12000 BTUs 220 v"
                },
                {
                    "code": "description",
                    "value": "Aire Acondicionado MMT12CDBWCCCE8 convencional 12000 BTUs 220 v"
                },
                {
                    "code": "price",
                    "value": "987900"
                },
                {
                    "code": "from_price",
                    "value": "987900"
                },
                {
                    "code": "brand",
                    "value": "MABE"
                }
            ],
            "product_categories": [
                {
                    "code": "Hogar/Electrodomesticos/Climatizacion"
                }
            ]
        },
        ... up to 100 products ...
    ],
    "texts_codes": [
        {
            "code": "price",
            "name": "valor"
        },
        {
            "code": "from_price",
            "name": "valor original"
        },
        {
            "code": "description",
            "name": "descripcion"
        },
        {
            "code": "title",
            "name": "titulo"
        },
        {
            "code": "brand",
            "name": "brand"
        }
    ],
    "categories_codes": [
        {
            "code": "Belleza/Planchas para el cabello",
            "name": "Belleza/Planchas para el cabello"
        },
        {
            "code": "Hogar/Electrodomesticos/Mas para el hogar",
            "name": "Hogar/Electrodomesticos/Mas para el hogar"
        },
        {
            "code": "Bebes/Alimentacion/Platos y utensilios/Platos",
            "name": "Bebes/Alimentacion/Platos y utensilios/Platos"
        },
        {
            "code": "Hogar/Articulos para el hogar/Textil bano y accesorios",
            "name": "Hogar/Articulos para el hogar/Textil bano y accesorios"
        },
        {
            "code": "Hogar/Electrodomesticos/Climatizacion",
            "name": "Hogar/Electrodomesticos/Climatizacion"
        }
    ]
}
```