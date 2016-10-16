## arSave
![arSave](https://cloud.githubusercontent.com/assets/9514022/17834409/554de8d6-673f-11e6-96be-f7dba1bd02f6.png)

* if (unsaved):
 * Save As
 * create folder
 * CHECK: overwrite existing save
 * select type (shot | asset), task (ANIM, RIG ...)

* input check (pipeline conformity: 010_shotName or assetName)

***

## arSaveAs
![arSaveAs](https://cloud.githubusercontent.com/assets/9514022/17834410/5a128368-673f-11e6-96dd-f590f85ccc09.png)

if (saved):
* Save
* version incrementation (v001+)
* user adding (arichter -> ar)
* PUBLISH: creates a PUBLISH & backup file
* executes task based scripts (ANIM, RIG ...)
* add comments

* checks for pipeline conformity (small check)
* open save folder
* switch to SaveAs to save current scene as new

***

## arLoad
![arLoad](https://cloud.githubusercontent.com/assets/9514022/17834408/4e16f42c-673f-11e6-9217-0f9f43c301ce.png)

* load
 * type (shot, asset)
 * open texture files
  * .tif, .exr
  * .ptx (in ptxview)

* load references of a file [.mb | .ma | .abc | .obj | .fbx]

* show modification date & file size
