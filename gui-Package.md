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


### General Description of Methods, Divided by Class 
* __MyFrame__
    * __get_gp()__\
returns the game panel
    * __startGame()__\
    starts the game
    * __startGame(int scenario,int id)__\
    starts the game with scenario and id
    * __shortestPath(int src, int dest)__\


* __GameStatus__
    *  __update(String data)__\
    updates game data from json string
    *  __get_pokemonNum()__\
    gets number of pokemon on graph
    *  __set_pokemonNum(int _pokemonNum)__\
    sets the number of pokemons in graph
    *  __get_moves()__\
return how many moves were made since the start of the game 
    *  __set_moves(int _moves)__\
    sets how many moves were made since the start of the game 
    *  __get_grade()__\
    the current grade
    *  __set_grade(double _grade)__\
    sets new grade
    *  __get_gameLevel()__\
    returns game level
    *  __set_gameLevel(int _gameLevel)__\
    sets game level
    *  __get_graph()__\
    returns graph path string
    *  __set_graph(String _graph)__\
    sets the graph path string
    *  __get_trainersNum()__\
    the number of trainers used in clone
    *  __set_trainersNum(int _trainersNum)__\
    set the number of trainers used in clone
    *  __is_isLogin()__\
    is user logged in
    *  __set_isLogin()__\
    set is user logged in
    *  __get_id()__\
    get game run id
    *  __set_id()__\
    set game run id
    *  __get_maxUserLevel()__\
    get max User Level
    *  __set_maxUserLevel(int _maxUserLevel)__\
    set max User Level
    *  __toString()__\
    return the GameStatus in string form

* __GamePanel__
    * __startGame(int scenario,int id,boolean isCloseWhenDone)__\
starts game with scenario and id
    * ___startGame()__\
starts game
    * __update(GameManager gm)__\
updates game data holder/manager
    * __getShowTotal()__\
returns value of show total - game final score
    * __setShowTotal(boolean showTotal)__\
sets value of show total - game final score
