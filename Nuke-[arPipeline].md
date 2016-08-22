![Nuke Video](https://cloud.githubusercontent.com/assets/9514022/17834334/6e6bca94-673b-11e6-83bc-a35af0d7c45d.png)

[Nuke Tutorial Video](https://vimeo.com/148166022)


***
### Toolbar
![Nuke Toolbar](https://cloud.githubusercontent.com/assets/9514022/17834469/a7a9ebdc-6741-11e6-8399-51c701a048e8.png)

* [arSave (Save | Save As)](https://github.com/alexanderrichter/arPipeline/wiki/arSave#arsave)
 * saves file
 * increment version
 * sets author initials
 * check pipeline conformity

* [arLoad](https://github.com/alexanderrichter/arPipeline/wiki/arSave#arload)
 * load existing comps
 * get an overview

* [arWrite](https://github.com/alexanderrichter/arPipeline/wiki/Nuke-%5BarPipeline%5D#arwrite-alt--w)
* Nodes (all gizmos in the nuke/gizmo folder)

* Plugins
 * rrSubmit ([Royal Render](http://www.royalrender.de/))

* Renderthreads (by [Vincent Ullmann](http://www.vincentullmann.com/))
 * render with multiple threads

* [arReport](https://github.com/alexanderrichter/arPipeline/wiki/arReport)
 * Report Error | Suggestion

* Help
 * open wiki at your webbrowser

***

### arWrite [ALT + W]
![arWrite](https://cloud.githubusercontent.com/assets/9514022/17834468/a51c2c0e-6741-11e6-925b-47a92517fe04.PNG)

* add status (previz, final ... in meta and file name)
* creates a PUBLISH copy (for edit)

* sets render path (EXR, JPG)
* open render path folder
* open render in RV player

* sets resolution
* letterbox (16:9, 21:9)
* set frame range

* add meta
 * file, time, user, frame range, current frame, status, project, comment
 * add comment

* submit: renderthreads | rrender | local
 * renderthreads: choose threads
 * local (WARNING: Just EXR works currently. please uncheck JPG)
* RENDER