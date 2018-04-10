**Previous Steps**
* Obtain an Impresee application `UUID`, this is a string with 36 characters that looks like this: `de7926d6-b560-4db1-b3d1-dbd9e2e8a0d3`. This code can be generated in the Impresee Console, or you can ask us to generate one for you.
* Get an `jpg` image of the product you are looking for (for more details see [image recommendations](#image-recommendations) section).

## Request
Impresee's image based search service is a `REST` service that takes an Impresee application `UUID` and a query image to search inside a one or more catalogs. The service is call by performing a `POST` request to: 

`https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/photo/<impresee application UUID>`
<br>

The body of this request is a `JSON` with two parameters:

1. `search_file_filename`: Name of the query image. This filename is used when storing the query image in Impresee's servers.
2. `search_file_base64`: Query image encoded in base64 format.

Figure 1 shows an example of this JSON.

![Impresee search request body](https://raw.githubusercontent.com/Impresee/public-documentation/master/image_request.png)

_Figure 1: Impresee search request body_

To reduce the size of the request’s body, Impresee servers supports requests with compressed bodies (we highly recommend using the supported compression). A client notifies an Impresee server that he is sending a compressed `JSON` by performing the following steps:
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

2. The object in the query image must be centered: To obtain good search results the object that is being looked for must be in the center of the image. For a reference see Figure 2. 
![Corrent and incorrect inputs](https://raw.githubusercontent.com/Impresee/public-documentation/master/img/cropped_image.jpg)

_Figure 2: Representation of how an incorrect and correct input looks like_

Note that this means that images should be **cropped** before searching, so that they mostly consider the object of interest.

## Response

Once the server has finished performing the search process it will return a `JSON`, which has the following fields:
* `status`: Exit status of the search process. 0 means that there were no errors, while 1 indicates that an error occurred. 
* `error_message`: Empty if status value is 0.
* `search_type`: In this case it will always be Image.
* `server_url`: Base url of the server.
* `query_url`: URL (with respect to `server_url`) where the query can be found.
* `search_uid`: Unique id of the search.
* `search_time_ms`: Time (in milliseconds) that took to finish the search.
* `products`: Array of products which images appear similar to the query. The array is ordered by the product's similarity to the query, meaning that the first product is the most similar. Each product has five fields:
  * `rank`: Position in the result list. A value of 1 indicates that product is the most similar to the query.
  * `catalog`: Catalog to which the products belongs.
  * `code`: SKU (or product code) given in the product feed.
  * `url`: URL of the product inside the e-commerce site.
  * `images`: List of the product images. Each of them has four fields:
    * `code`: Image code. 
    * `name`: Name assigned to the specific image code.
    * `value`: Image thumbnail url (with respect to `server_url`) where this specific image can be found. 
    * `is_match`: true if this image is the one that matched the query. False otherwise.


Figure 3 shows an example of a search result. Now, note that  the size of this kind of `JSON` can be around 50KB. To reduce the time it takes the client to download the response, Impresee servers support sending a compressed `JSON` as a response. To ask the server to send a compressed response the following must be done:
1. Ask the server to compress the search result by adding an `Accept-Encoding: gzip` header to the search request. Note that the server may decide not to compress the `JSON` if it is too small.
2. Receive the response from the server and verify it it contains a 
`Content-Encoding: gzip` header. If it does it means that the body has been compressed using the `GZip` algorithm.
3. Decompress the body and parse the `JSON`.

![JSON obtained after performing a search](https://raw.githubusercontent.com/Impresee/public-documentation/master/image-response.png)
_Figure 3: JSON obtained after performing a search_
