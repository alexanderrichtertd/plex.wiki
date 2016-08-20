![Maya arPipeline](https://cloud.githubusercontent.com/assets/9514022/17834333/6a1ddd1a-673b-11e6-88e8-130194833080.png)

[Maya Tutorial Video](https://vimeo.com/173143116)

***

### Shelf
![arShelf](https://cloud.githubusercontent.com/assets/9514022/17834413/5cf0f574-673f-11e6-982a-cbd7a0a30833.png)

***

### arAlembicExport
![arAlembicExport](https://cloud.githubusercontent.com/assets/9514022/17834407/4c5f40c6-673f-11e6-9c62-eb6e7b3052a8.PNG)
* merged export (one file)
 * adds "name" attribute to every mesh shape
 * exports alembic to "PUBLISH" with an attribute "name" 

* unmerged export (seperate files)
* hidden (show or hide hidden objects in export)

* group export (cam, light, assets etc.)
* selected objects
* set start & end frame (standard: animation range)

> Alembic Export
* OUT
 * what is checked?
 * merge (checked): one abc will be exported (PUBLISH)
 * merge (unchecked): every check will be exported separately as abc
 * hidden (checkd) will export hidden files
 * hidden (uncheckd) will not export hidden files