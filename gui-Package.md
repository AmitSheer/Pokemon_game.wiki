# Structure
![Package gui](https://user-images.githubusercontent.com/26150015/102695900-05065b00-4233-11eb-9156-563b142e001f.png)

## gui Package Classes
* MyFrame\
extends on Javas already existing JFrame class
* GamePanel\
extends on JPanel class. Used to showcase the scenario running and other useful data.
* GameStatus\
Holds Game Data, time to end and others
* GameInputPanel\
extends JPanel. Allows user to input the scenario to run


## General Description of Methods, Divided by Class 
* __MyFrame__
    * __startGame(int scenario,int id)__\
    starts the game with scenario and id

* __GamePanel__
    * __startGame(int scenario,int id,boolean isCloseWhenDone)__\
starts game with scenario and id, and tells it if the frame will close after you finish the game run
    * __update(GameManager gm)__\
updates game data holder/manager

* __GameInputPanel__\
Reads the data from the user input data
