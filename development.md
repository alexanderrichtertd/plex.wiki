[![plex_10_developmentintroduction](https://user-images.githubusercontent.com/9514022/29495210-5c62771e-85ba-11e7-8b04-e85521dda3c8.PNG)](https://youtu.be/7S6PjIr6PBE)

![plex_11_dev_config](https://user-images.githubusercontent.com/9514022/30291358-ea660196-9732-11e7-8e3d-73ea159ff91d.png)

```python
# DEBUGING
# INIT PLEX PATHS
data_path   = 'D:/plex/exe'    # replace with your data path
extern_path = data_path + '/windows'
github_path = data_path + '/windows/github'
sys.path.append(data_path)
sys.path.append(extern_path)
sys.path.append(github_path)
import pipeline
pipeline.Setup()

# HERE happens the action and classes
```