# GameClient Package
contains all of the relevant classes for running the game client

##Usage

## Inner Packages
* gui\
holds all classes used for the GUI
* util\
holds classes used for the game mechanics
* GameLogic\
holds the games Play mechanics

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

## GameLogic Package
Holds classes that communicate with the server and control the game flow.

### GameLogic Package Classes
 * Game\
control games flow, communicates with the server and updates relevant classes with data from server
* GameManager\
organizes data from server
* Pokemon\
Holds data for location and value of pokemon to catch
* PokemonTrainer\
Holds data for location, current value and path to nearest pokemon
### General Description of Methods, Divided by Class 

* __Game__
    * __getKey()__\
returns the key
    * ___getLocation()__\
returns node currents location
    * __getWeight()__\
returns the weight of the edge
    * __setLocation(geo_location p)__\
sets node current location
    * __setWeight(double w)__\
sets the node current weight
    * __getInfo()__\
returns the info held on graph
    * __setInfo(String s)__\
sets the info held in graph
    * __getTag()__\
returns current graph tag
    * __setTag(int t)__\
sets current graph tag
    *  __toString()__\
    return the node in string form

* __GeoLocation__
    * __x()__\
returns the x coordinates 
    * __y()__\
returns the y coordinates
    * __z()__\
returns the z coordinates
    * __distance(geo_location g)__\
calculates the distance between two points
    *  __toString()__\
    return the node in string form

* __GraphParser__
    * __Json2Graph(JsonReader reader)__\
converts text in JSON format to Graph and returns it
    * __Json2Graph(String json)__\
converts text in JSON format to Graph and returns it
    * __Graph2Json(directed_weighted_graph graph)__\
converts graph to JSON format and returns it
 
* __Tarjan__
    * __getSccNodes()__\
returns a list of list, that contains all of the scc in a certain graph
    * __init(directed_weighted_graph g)__\
returns if the true if the **entire** graph is scc