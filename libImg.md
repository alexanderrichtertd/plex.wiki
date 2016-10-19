Functions to handle button images, icons and images.

```python
# @BRIEF  get the img/icon for your btn/lbl of the project or master pipeline
#
# @PARAM  name string. folder and name of the image
#
# @RETURN string. image path
STRING getImg(name = "btn/btnHelp48")


# @BRIEF  gets path to report image
STRING getReportImg(reportImgPath, image = False)


# @BRIEF  sets user image to label
#
# @PARAM  QLabel imgObj, STRING userId
VOID setUserImg (QLabel imgObj, STRING userId = "")


# @BRIEF  removes temp image
STRING rmTmpImg()

```