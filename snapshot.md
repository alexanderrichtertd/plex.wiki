Creates screenshot, viewer/viewport and render snapshot images.

```python
default_tmp_path = os.path.normpath(os.getenv('DATA_USER_PATH').split(';')[0] + '/tmp_img.jpg')

#*********************************************************************
# SCREENSHOT
# Creates a screenshot of the main screen and saves it
take_screenshot(img_path=default_tmp_path)


#*********************************************************************
# RENDER | SNAPSHOT IMAGES
nuke_viewerSnapshot(img_path=default_tmp_path)
maya_viewportSnapshot(img_path=default_tmp_path)
maya_renderSnapshot(img_path=default_tmp_path)


#*********************************************************************
# CREATE TEMP IMG
create_any_screenshot(WIDGET, ui='')
create_screenshot(WIDGET, ui='')
create_screenshot_render(WIDGET, ui='')
create_screenshot_viewport(WIDGET, ui='')
save_snapshot(save_dir, img_path='', use_save_dir=False)
```