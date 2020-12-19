Holds classes that communicate with the server and control the game flow.

## Structure
![Package GameLogic](https://user-images.githubusercontent.com/26150015/102695099-ee113a00-422d-11eb-8cf0-3d5e387cebeb.png)

## GameLogic Package Classes
 * Game\
control games flow, communicates with the server and updates relevant classes with data from server
* GameManager\
organizes data from server
* Pokemon\
Holds data for location and value of pokemon to catch
* PokemonTrainer\
Holds data for location, current value and path to nearest pokemon
* ShortestPath\
Finds the shortest path to an object on the graph using the Algorithms implemented

### General Description of Methods, Divided by Class 
* __Game__
    * __startGame(GamePanel panel,int scenario,int id)__\
tells the game to run with specific scenario and id
    * __isRunning()__\
checks if the process of the game is running
    * __gameStop()__\
stops the game run and the thread that runs it

* __GameManager__
Plus implemented a getter and setter for each field.
    * __updateTrainerPath(List<node_data> pathToPokemon, int trainerId)__\
updates the path a trainer needs to follow to catch a pokemon
    * __updateEdge(Pokemon fr, directed_weighted_graph g)__\
find and updates edge for a pokemon
    * __json2Pokemons(String fs, directed_weighted_graph graph)__\
converts JSON string of pokemons to a Pokemon Object
    * __getTrainers(String aa, directed_weighted_graph gg)__\
converts a JSON and updates the current trainers held in GameManager
    * __w2f(directed_weighted_graph g, Range2D frame)__\
converts game to size to fit new panel size


* __Pokemon___\
    Holds all of the data relevant to the Pokemon, location, value and current edge. \
Plus implemented a getter and setter for each field.
 
* __PokemonTrainer__\
Implemented a getter and setter for each field.
    * __update(String json)__\
     updates all of the data of the trainer from JSON format string

* __ShortestPathAlgo__
    * __findShortestForAgents(GameManager _gm)__\
this will find the shortest path on a given graph, while taking into account distance, pokemons on the same edge, taken pokemon and scc
   