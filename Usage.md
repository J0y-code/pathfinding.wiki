# class and methods (1)
```PFSParser``` is the class were we load a navigation file ```.pfs```

```Ai``` is the class which contain the Ai logic.

For now, the class is low-level implementation with just the task ```move_along_path```, ```follow```, and ```wander tasks```.

## exemple
```python
from direct.showbase.ShowBase import ShowBase

from pathfinding.parser import PFSParser
from pathfinding.ai import Ai

class MyApp(ShowBase):
    def __init__(self):
        self.world = loader.loadModel('world.egg')
        self.pnj = loader.loadModel('pnj.egg') #neutral pnj
        self.ennemy = loader.loadModel('ennemy.egg') #the ennemy, will follow self.pnj

        self.aiworld = PFSParser("aiworld.pfs")
        self.areas, self.points, self.graph = self.aiworld.load()

        # Create the pnj and reparent to render
        self.pnj_ai = Ai(points=self.points, graph=self.graph, areas=self.areas, model=self.pnj)
        self.pnj_ai.Ai_node.reparentTo(self.parent.render)

        # Create the ennemy and reparent to render
        self.ennemy_ai = Ai(points=self.points, graph=self.graph, areas=self.areas, model=self.ennemy)
        self.ennemy_ai.Ai_node.reparentTo(self.parent.render)

        self.ennemy_ai.aitarg = self.pnj_ai # define the ennemy's target is pnj

        taskMgr.add(self.pnj_ai.move_along_path, f"MoveTask_{id(self.ai)}") #movement task for self.pnj_ai
        taskMgr.add(self.ennemy_ai.move_along_path, f"MoveTask_{id(self.ai)}") #movement task for self.ennemy_ai

        #behaviour task
        taskMgr.doMethodLater(0.05, lambda task: self.ennemy_ai.follow(task), f"FollowTask_{id(self.ai)}")
        taskMgr.add(self.pnj_ai.wander, f"Wander_task_{id(self.ai)}") #movement task for self.pnj_ai

App = MyApp()
app.run()

```