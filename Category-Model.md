Categories are used to determine how the products are displayed and organized on the site. For purposes of this application, the Categories are used to determine multiple aspects of product use and need. This model will need the most work to stream-line. Currently this is just a data-dump.

Description|Type|Field|CSV Name
-----------|----|-----|--------
Category ID|**[int]**|**_ID_**|categoryid
Category ID of Parent Category|**[int]**|**_Parent_**|parentid
Name of Item Category|**[string]**|**_Name_**|categoryname
Display Order Prevalence|**[int]**|**_DisplayOrder_**|categoryorder
Is the category visible|**[bool]**|**_Visibility_**|categoryvisibile
Alternate URL for Category|**[string]**|**_AlternateURL_**|alternateurl
SEO title|**[string]**|**_MetaTagTitle_**|metatag_title
SEO Description|**[string]**|**_MetaTagDescription_**|metatag_description
Is this a filter category|**[bool]**|**_FilterCategory_**|filtercategory
Short description of the Category|**[string]**|**_DescriptionShort_**|categorydescriptionshort
Category Description|**[string]**|**_Description_**|categorydescription
SEO Keywords (should be blank)|**[string]**|**_MetaTagKeywords_**|metatag_keywords
The secondary description located below the product|**[string]**|**_DescriptionBelowProducts_**|categorydescription_belowproducts
Custom SQL Filter|**[string]**|**_CustomWhereClause_**|custom_where_clause
Is the category hidden|**[bool]**|**_Hidden_**|hidden

The following fields may or may not stay. The ones starting with '??' are the most questionable of purpose and intent.

Description|Type|Field|CSV Name
-----------|----|-----|--------
?? How many rows to be displayed|**[int]**|**_DisplayRows_**|display_rows
Display “List Price”|**[bool]**|**_DisplayListPrice_**|display_showlistprice
Display “You Save”|**[bool]**|**_DisplayYouSave_**|display_showyousave
* Display “Description Short” **[bool] _displayDescriptionShort_**
* Display “Availability **[bool] _displayAvailability_**
* Display the featured products only **[bool] _displayFeaturedProductsOnly_**
* ??Default sort by **[string] _defaultSortBy_**
* Category URL Text **[string] _linkTitleTag_**
* Graphic Placement **[string] _graphicPlacement_**
* SubCaqtegory Display Mode **[string] _subCategoryDisplayMode_**
* Number of subcategory display columns **[int] _subCategoryDisplayColumns_**