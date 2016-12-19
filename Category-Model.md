Categories are used to determine how the products are displayed and organized on the site. For purposes of this application, the Categories are used to determine multiple aspects of product use and need. This model will need the most work to stream-line. Currently this is just a data-dump.

* Category ID **[int] _id_**
* category id of parent category **[int] _parentID_**
* Name of Category **[string] _name_**
* Display order prevalence **[int] _displayOrder_**
* Is the category visible **[bool] _visibility_**
* Alternate URL for Category **[string] _alternateURL_**
* SEO title **[string] _metaTagTitle_**
* SEO Description **[string] _metaTagDescription_**
* Is this a filter category **[bool] _filterCategory_**
* Short description of the Category **[string] _descriptionShort_**
* Category Description **[string] _description_**
* SEO Keywords (should be blank) **[string] _metaTagKeywords_**
* The secondary description located below the product **[string] _descriptionBelowProducts_**
* Custom SQL Filter **[string] _customWhereClause_**
* Is the category hidden **[bool] _hidden_**

The following fields may or may not stay. The ones starting with '??' are the most questionable of purpose and intent.

* ??Display rows **[int] _displayRows_**
* Display “List Price” **[bool] _displayListprice_**
* Display “You Save” **[bool] _displayYousave_**
* Display “Description Short” **[bool] _displayDescriptionShort_**
* Display “Availability **[bool] _displayAvailability_**
* Display the featured products only **[bool] _displayFeaturedProductsOnly_**
* ??Default sort by **[string] _defaultSortBy_**
* Category URL Text **[string] _linkTitleTag_**
* Graphic Placement **[string] _graphicPlacement_**
* SubCaqtegory Display Mode **[string] _subCategoryDisplayMode_**
* Number of subcategory display columns **[int] _subCategoryDisplayColumns_**