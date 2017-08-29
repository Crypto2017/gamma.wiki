# Quickstart

A simple one-file Gamma-Application. 
```python
from gamma import Gamma
from gamma.gui import GridLayout,Button

app = Gamma() #Initialize main class.
app.setTitle("My first Gamma-Application.") #Sets window title.
    
grid=GridLayout(app)
button=Button("Press me!") 
grid.add(button, 0, 0) #Places button in grid at row=0,column=0
     
@button.clicked    #Binds function 'click' to the Button.clicked trigger
def click():
    button.setText("Hello World!")

app.loop()
#while app.running:
#    app.update()
#    app.render()
```


    

