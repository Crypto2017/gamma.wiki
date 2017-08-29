# Quickstart

    ```python
    from gamma import Gamma

    app = Gamma()
    
    grid=GridLayout(app)
    button=Button("Press me!")
    grid.add(button,0,0)
    
    @button.clicked
    def click():
        button.setText("Hello World!")

    app.loop()
    #while app.running:
    #    app.update()
    #    app.render()
    ```


    

