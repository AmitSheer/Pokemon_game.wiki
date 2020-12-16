# GameLogic Package
Holds classes that communicate with the server and control the game flow.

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
    * __getType()__\
converts text in JSON format to Graph and returns it
    * __getType()__\
converts text in JSON format to Graph and returns it
    * __getType()__\
converts text in JSON format to Graph and returns it
    * __getType()__\
converts text in JSON format to Graph and returns it
    * __getType()__\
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