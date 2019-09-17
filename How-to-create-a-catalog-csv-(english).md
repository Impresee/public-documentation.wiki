# How to create a catalog of products

The set of products to perform the searches can be described via a CSV. This file contains all product information that is required to perform searches and display search results: categories, images, and product textual attributes. The CSV file has the following structure:


| Id  | Title  | URL | Image URL | [Description] | [Price]  | [Category]  | [Normal Price]  |
| ----|--------|-----|-----------|---------------|----------|-------------| -------------   |


Each row of the document will contain a single product information, an example can be seen below:

```csv
"sku_1", "PRODUCT 1", "https://my-online-store.com/products/sku_1", "https://my-online-store.com/images/sku_1/image1.jpg", "Product 1 description", "9990", "Category 1"
"sku_2", "PRODUCT 2", "https://my-online-store.com/products/sku_2", "https://my-online-store.com/images/sku_2/image1.jpg", "Product 2 description", "200", "Category 2"
```

The different values must be specified between double quotes ***('' ")***. Values must be separated using commas ("**,**"). Values between **[ ]** are currently optional. In case that the value doesn't exist it must be left blank (example: "value ,, value"). Note that the order of the columns is fixed, that means that the first column is the sku value, the second one is the product title and so on.

* The `Id` attribute defines the product code, which must be unique inside the catalog. Typically, it is the SU of the product, though it may be any other ID.

* The `Title` corresponds to the title (or name) of the product.

* The `URL` attribute is the link to the e-commerce page, where product details can be found.

* The `Image URL` attribute is a public URL where the first image of each product, that is the main one. Impresee's servers will download the product image from this URL.

* The `Description` attribute corresponds to the detailed description of the product. This description is used in the text-based search.

* The `Price` attribute is the price of the product.

* The `Category` attribute defines de category which the product belongs to.

## Observations

* Do NOT include the header (with the name of the columns) as the first row of the file.
* If any value contains a comma (`,`), the the value MUST be surrounded by double quotes.
* Any special character (new line character, double quotes, among others) must be escaped.


## Example

An example of a valid catalog can be found [here](https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.Example.csv)
