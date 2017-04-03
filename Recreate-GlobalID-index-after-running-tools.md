After you run the tool, the index on the GlobalID field gets changed to not unique.

![Unique key](https://cloud.githubusercontent.com/assets/2707285/24379277/67fa748c-1314-11e7-9486-9ded016f331e.png)

To fix this, recreate another index on the feature class on the GlobalID field and make the index unique.
Follow these steps:
http://pro.arcgis.com/en/pro-app/tool-reference/data-management/add-attribute-index.htm