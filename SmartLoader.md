> IN DEVELOPMENT

A quick and everywhere accessable loader that allows you with simple typing to load everything everywhere.


## Start
- 2x SHIFT
- appear on mouse position
- prewritten and selected last selection
- auto-suggest while writing

![smart_loader](https://user-images.githubusercontent.com/9514022/26883754-58d6206a-4b9e-11e7-9cd1-07c929543ccb.png)

## Shortcuts
keys          | comment
----          | -----
2x SHIFT      | open SmartLoader     
RETURN        | accept current selection
CTRL + RETURN | accept default selection
ESC           | close
<- & ->       | select different areas (scripts, shots, assets)
up & down     | select different options (software: maya, nuke)

## Preferences (project or user)
### options & order
- [x] shots
- [x] assets
- [x] scripts
- [x] software   
  show options: [5] 

### others
- [x] preview (slower)      
  thumbnail of the shots or assets
- [x] comment (slower)    
  comment/description of shots, assets and scripts
- [x] appear on mouse position   
  else in mid screen
- [x] caching (faster)   
  shots and assets are cached after start (thread) into a yml file and are refreshed for next use
  - [x] global    
  for everyone in the network (everyone uses the same file)
  - [ ] local   
  for yourself locally
- [x] include/exclude by name    
[empty - none, * - all, *a* - starting/ending with]

## Smart
- Where?   
  OS or Software
- When?   
  Project state & current time      
  End of project -> rendering/compositing. Evening -> Publish
- Who?   
  Preference & history    
  Last use as pre selection
- What?   
  Work position     
  Animation -> shots in Maya