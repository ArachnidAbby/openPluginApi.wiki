### All that is really necessary for loading plugins is a portion of your code to load the plugins and a class that handles functions inside the plugins themselves.

***

#### There are template classes. All are listed below.

`ApiCreator.ApiTemplates.BlankApi ` 

`ApiCreator.ApiTemplates.EnableDisableApi`


***

#### Example Main File

```python
#Main.py
from OpenPluginApi import ApiCreator

global foo
foo = "p"

class myCustomPluginApi(ApiCreator.ApiTemplates.EnableDisableApi):
    def __init__(self,v,n):
        super().__init__(version = v,name = n)
    def start(self):
        self.FUNCS['ENABLE']()
        self.FUNCS['DISABLE']()
    def test(self):
        global foo
        print(foo)
        Nugget+="+"
    
def main():
    d = dict(locals(), **globals())
    ApiCreator.PluginLoader.load("examplePlugin.py",d,d)

main()
print(foo)
```

***


#### Example Plugin

```python
#examplePlugin.py
plugin = myCustomPluginApi('0.1', 'my plugin')
name = plugin.INFO["name"]
version = plugin.INFO["version"]

@plugin.Enable
def onEnable():
    print(f"loaded {name} version {version}")
    plugin.test()

@plugin.Disable
def DisableFunction():
    plugin.test()
    print('pluginDisable')

plugin.start()
```