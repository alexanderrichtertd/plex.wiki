> PATH: lib/libSnapshot

Create screenshot, viewer/viewport and render snapshot images.

```python
default_tmp_path = os.path.normpath(os.getenv('DATA_USER_PATH').split(';')[0] + '/tmp_img.jpg')

#*********************************************************************
# SCREENSHOT
# creats a screenshot of the main screen and saves it
def take_screenshot(img_path=default_tmp_path)


#*********************************************************************
# RENDER | SNAPSHOT IMAGES
def nuke_viewerSnapshot(img_path=default_tmp_path)
def maya_viewportSnapshot(img_path=default_tmp_path)
def maya_renderSnapshot(img_path=default_tmp_path)


#*********************************************************************
# CREATE TEMP IMG
def create_any_screenshot(WIDGET, ui='')
def create_screenshot(WIDGET, ui='')
def create_screenshot_render(WIDGET, ui='')
def create_screenshot_viewport(WIDGET, ui='')
def save_snapshot(save_dir, img_path='', use_save_dir=False)
```