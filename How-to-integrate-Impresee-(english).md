**Previous Steps**
* Obtain an Impresee application `UUID`, this is a string with 36 characters that looks like this: `de7926d6-b560-4db1-b3d1-dbd9e2e8a0d3`. This code can be generated in the Impresee Console, or you can ask us to generate one for you.
* Get an `jpg` image of the product you are looking for (for more details see [image recommendations](#image-recommendations) section).

## [Request](#request)
Impresee's image based search service is a `REST` service that takes an Impresee application `UUID` and a query image to search inside a one or more catalogs. The service is call by performing a `POST` request to `https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/photo/<impresee application UUID>`

The body of this request is a `JSON` with two parameters:

`search_file_filename`: Name of the query image. This filename is used when storing the query image in Impresee's servers.

`search_file_base64`: Query image encoded in base64 format.

Figure 1 shows an example of this JSON.


Figure 1: Impresee search request body

To reduce the size of the request’s body, Impresee servers supports requests with compressed bodies, this is the recommended….. A client notifies an Impresee server that he is sending a compressed JSON by performing the following steps:
Compress the JSON by using the GZip algorithm.
Add the Content-Encoding: gzip header to the request. By doing this the server will decompress the body of the request before processing it.
Note that Compressing the search message is critical for obtaining good upload times.


## [Image Recommendations](#image-recommendations)

## [Response](#response)


