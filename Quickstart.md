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
Pong-Game
```python
from gamma import Gamma
from gamma.game import Sprite
from gamma.gui import GridLayout, Label, Canvas
from gamma.evt import Signal,WASD,Arrows

app=Gamma()
app.setTitle("Pong")

ball=Sprite(x=0,y=0,w=50,h=100,tag="ball")
cv=Canvas(app.width,app.height)
cv.addSprite(Sprite(0,0,50,100,tag="left"),
             Sprite(app.width-50,0,50,100,tag="right"),
             ball)

right_score=Signal(0)
left_score=Signal(0)

right_ctrl=WASD(app)
left_ctrl=Arrows(app)

right_label=Label(signal=right_score)
left_label=Label(signal=left_score)

grid=GridLayout(app)
grid.add(cv, 0 , 0, 1, 2) #row,column,rowspan,columnspan
grid.add( (right_label, 0, 0) , (left_label, 0, 1))

@right_ctrl.up
def rup():
    cv["right"].up()

@right_ctrl.down
def rdown():
    cv["right"].down()

@left_ctrl.up
def lup():
    cv["left"].up()

@left_ctrl.down
def ldown():
    cv["left"].down()

@app.update
def borders():
    borders=ball.touchBorders(cv)
    if borders["top"] or borders["bottom"]: ball.reverseY()
    if borders["right"]:
        left_score.set(left_score.get()+1)
        ball.reverseX()
    elif borders["left"]: 
        right_score.set(right_score.get()+1)
        ball.reverseX()

@ball.collide
def collide(obj):
    ball.reverseX()
    ball.velo(0,obj.y_velo)

@app.start
def load():
    ball.velo(20,0)

app.loop()

```


    

