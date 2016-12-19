# Product Model

The product model represents the products found within the Reyers Volusion website. The website contains a 'Parent Product' to represent the item that is ordered. This is what the customer sees when they visit the product page. The 'Child Product' represents the inventory items. With shoes, this will be the size / length combination of the product. Each 'Child Product' is associated with a SKU within the internal database. Currently this data is not available. Only the data from the site will be processed within the program.

## Structure of the Product class model:
* List of Category IDs assigned to the shoe **[List<Category>] _categoryIDs_**
* List of Option IDs assigned to the shoe **[List<Option>] _optionIDs_**
* Product Code **[string] _productCode_**
* Product Name **[string] _productName_**
* Date product first displayed **[DateTime] _displayBeginDate_**
* Is the product taxable **[bool] _taxableProduct_**
* Is the product hidden **[bool] _hideProduct_**
* Shortened version of the product name **[string] _productNameShort_**
* Short statement of product (mens/womens/accessories) **[string] _productDescriptionShort_**
* SEO Title **[string] _metaTag_Title_**
* SEO Description **[string] _metaTag_Description_**
* SEO Photo alternative text **[string] _photo_AltText_**
* Is the product designated as a sale product (shouldn’t be used) **[string] _saleText_**
* Manufacturer of the product **[Vendor] _itemVendor_**

Apply to both due to errors in database on the internet
* Price of product **[float] _productPrice_**

Only applies to parent products
* List of Child Products assigned to the shoe **[List<ChildProduct>] _childProducts_**
* Determine if seen on home page **[int? or bool] _homePageSection_** Note: Unsure if this should be an **int** or **bool**. This will be determined during testing of data from the downloaded database.
* HTML of product description **[string] _productDescription_**
* Keyword for SEO (no longer to be used, blank it out) **[string] _metaTagKeywords_**

Only applies to child products
* Number of shoes in stock **[int] _stockStatus_**
