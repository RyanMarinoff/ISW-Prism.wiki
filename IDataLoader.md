All code that would be used to read and write the files for the website would be placed within the IDataLoader. This will be a static class so that it does not need to be instantiated. It will basically be just a couple of function calls, ready to be compiled as a .dll in a future update.

### LoadOptions | LoadCategories | LoadVendors

With the first three public functions, you will pass the file location (as a string) and a reference to the List of the object to be filled. The function will fill this list with the data that is presented within the file location.

### LoadProducts

This public function will require the data of the options, categories and vendors to be already loaded. Due to this, the file location and a reference to the List of Products, Options, Categories, and Vendors all will be passed. Only the Products will be modified.

### ProcessCSV

This private function will read the CSV file, determine the headings and data, format it into a Dictionary of string|string, and then return that Dictionary to the caller. This is used within the functions that process the different models.

### CreateCSV

This function will take two lists, a string and an object (either Options, Categories, Vendors, or Products) and write the data into a CSV file that can be used to upload to the website database. The string will be the fields that have been changed, and the objects will be the items that were changed.