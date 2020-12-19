# GameLogic Package
Holds classes that communicate with the server and control the game flow.

## Structure
![Package gameClient](https://user-images.githubusercontent.com/26150015/102694793-f5cfdf00-422b-11eb-89ca-e0096d884073.png)

## GameLogic Package Classes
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

* __GameManager__
    * __getTime()__\
returns time until game ends 
    * __setTime(Date time)__\
sets time until game ends
    * __updateTrainerPath(List<node_data> pathToPokemon, int trainerId)__\
updates the path a trainer needs to follow to catch a pokemon
    * __getPokemons()__\
returns a list of all pokemons
    * __setPokemons(HashSet<Pokemon> pokemons)__\
sets a new set of pokemons
    * __setPokemons(String pokemons)__\
sets a new set of pokemons
    * __getAlgo()__\
returns current algo used
    * __setAlgo(dw_graph_algorithms _algo)__\
sets a new algo to use
    * __getTrainers()__\
returns trainers
    * __getTrainer(int id)__\
returns a specific trainer with given id
    * __setTrainers(List<PokemonTrainer> trainers)__\
sets new trainers
    * __getGraph()__\
return current graph used
    * __setGraph(directed_weighted_graph _graph)__\
sets graph to be used
    * __getGameStatus()__\
returns current game status
    * __setGameStatus()__\
sets a new game status
    * __updateEdge(Pokemon fr, directed_weighted_graph g)__\
find and updates edge for a pokemon
    * __json2Pokemons(String fs, directed_weighted_graph graph)__\
converts JSON string of pokemons to a Pokemon Object
    * __getTrainers(String aa, directed_weighted_graph gg)__\
converts a JSON and updates the current trainers held in GameManager
    * __w2f(directed_weighted_graph g, Range2D frame)__\
converts game to size to fit new panel size
    *  __toString()__\
    return the node in string form

* __Pokemon___
    * __getType()__\
converts text in JSON format to Graph and returns it
    * __setType(int _type)__\
sets the pokemon type
    * __getEdge()__\
gets current edge
    * __setEdge(edge_data _edge)__\
sets the current edge
    * __getLocation()__\
return current location
    * __setLocation(geo_location _pos)__\
updates current location
 
* __PokemonTrainer__
    * __getPathToPokemon()__\
returns list of nodes the trainer needs to go through
    * __getNextPoke()__\
return the next pokemon the trainer needs to eat
    * __setNextPoke(Pokemon nextPoke)__\
sets the next pokemon the trainer needs to eat
    * __setPathToPokemon(List<node_data> pathToPokemon)__\
sets the new path the trainer needs to follow
    * __update(String json)__\
     updates all of the data of the trainer from JSON format string
    * __getID()__\
return trainers id
    * __setID(int ID)__\
sets trainers id
    * __get_curr_node()__\
return current node trainer is on
    * __set_curr_node(int _curr_node)__\
sets new node trainer is on
    * __set_speed(double _speed)__\
sets the trainer current travel speed
    * __get_money()__\
return the total value of pokemons the trainer collected
    * __set_money(double _value)__\
sets new total value of pokemons the trainer collected
    * __set_next_node(int _next_node)__\
sets next node to visit
        * __getLocation()__\
return returns trainer current location
    * __setLocation(geo_location _pos)__\
sets trainer new location
       * __get_dest()__\
returns trainer destination
    * __getEndNodeId()__\
the last node trainer needs to go to
    * __get_curr_edge()__\
returns current edge trainer is on
    * __set_curr_edge(edge_data _curr_edge)__\
sets a new edge the agent is on