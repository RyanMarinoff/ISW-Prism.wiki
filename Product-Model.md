The `Product` model represents the products found within the Reyers Volusion website. The website contains a '[[Parent Product|Parent-Product-Model]]' to represent the item that is ordered. This is what the customer sees when they visit the product page. The '[[Child Product|Child-Product-Model]]' represents the inventory items of shoes, this will be the size / length combination of the product. Each product item is associated with a SKU within the internal database. Currently this data is not available. Only the data from the site will be processed within the program.

The class is marked as abstract so that the `Product` class is not instantiated. The `ParentProduct` and `ChildProduct` classes are derived from this class.

**Note:** This requires the data within Category, Option, and Vendor data

# Structure of the Product class model:
Description|Type|Field|CSV Name
-----------|----|-----|--------
Product Code|**[string]**|**_ID_**|productcode
List of Category IDs assigned to the shoe|**[List\<Category\>]**|**_Categories_**|categoryids
List of Option IDs assigned to the shoe|**[List\<Option\>]**|**_Options_**|optionids
Product Name|**[string]**|**_Name_**|productname
Date product first displayed|**[DateTime]**|**_DisplayBeginDate_**|displaybegindate
Is the product taxable|**[bool]**|**_Taxable_**|taxableproduct
Is the product hidden|**[bool]**|**_Hidden_**|hideproduct
Shortened version of the product name|**[string]**|**_ShortName_**|productnameshort
Short statement of product (mens/womens/accessories)|**[string]**|**_ShortDescription_**|productdescriptionshort
SEO Title|**[string]**|**_MetaTagTitle_**|metatag_title
SEO Description|**[string]**|**_MetaTagDescription_**|metatag_description
SEO Photo alternative text|**[string]**|**_PhotoAltText_**|photo_alttext
Is the product designated as a sale product|**[string]**|**_SaleText_**|customfield1
Manufacturer of the product|**[Vendor]**|**_ItemVendor_**|productmanufacturer

Apply to both due to errors in database on the internet

Description|Type|Field|CSV Name
-----------|----|-----|--------
Price of product|**[float]**|**_ProductPrice_**|productprice