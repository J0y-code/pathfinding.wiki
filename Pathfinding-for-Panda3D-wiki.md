# Pathfinding for Panda3D wiki!
## Warning
The repository is on test and there is no pip installation

## Requirements
* numpy
* scipy

```cmd
pip install numpy scipy
```
## Preparations
### Tree
exemple of a project tree
```tree
project
  |-main.py
  |-Assets
     |-models
     |-textures
     |-sound
     |-modules
         |-pathfinding <-- here is the pathfinding project
```
### importation /!\ based on the exemple tree
```python
from Assets.modules.pathfinding.parser import PFSParser
from Assets.modules.pathfinding.ai import Ai
```

### importation
```python
from pathfinding.parser import PFSParser
from pathfinding.ai import Ai
```