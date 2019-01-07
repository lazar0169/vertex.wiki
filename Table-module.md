***
## Functionalities
* hide/show columns after data is remotely filtered
Dropdown which is used to select visible columns should have class `table-element-select-columns` and data-target attribute with the value of targeted table.  
_data-target attribute is subject to change and code refactor_
Displaying or hiding columns is at the end of `GenerateTableRows` function, if there are any rows to be displayed.

***
## Events
* processRemoteData  
**Optional**
Event that is triggered before right after remote data is received from remote and before rows are rendered. It is used to manipulate and parse received data into format that is acceptable by `table\update` event.