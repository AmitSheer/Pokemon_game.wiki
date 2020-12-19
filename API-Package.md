# API
To work with the project you need to:\
1. create an instance of the graph itself: `DWGraph_DS graph = new DWGraph_DS()`
2. create an new node instance: `NodeData node = new NodeData({KEY})`
3. add nodes to the graph by giving the function a specific key: `graph.addNode(key)`, add as many as you need.
4. add edges, connections: `graph.addEdge(node2key,node1key)`
5. create an instance of the graph algorithm: `DWGraph_Algo algo = new DWGraph_Algo()`
6. initialize the algo with the graph you created: ` algo.init(graph)`
7. then use the methods provided to run and use the graph:\
    * `algo.isConnected()` to check if the graph you created all nodes connect
    * `algo.shortestPath(src,dest)` to find all the nodes between the src node to the dest node
    * `algo.shortestPathDist(src,dest)` to find how many nodes are between the src node to the dest node

## Structure
![Package gameClient](https://user-images.githubusercontent.com/26150015/102694793-f5cfdf00-422b-11eb-89ca-e0096d884073.png)
## Classes
* __DWGraph_Algo__\
    Responsible for running the algorithm on specific graph
* __DWGraph_DS__\
    Controls the graph. Adding,Removing nodes and creating connections between nodes
* __EdgeData__\
    Saves the data of an edge in the graph
* __NodeData__\
    Save the location and key of node in graph
* __GeoLocation__\
    Save the location in x,y,z graph
* __GraphParser__\
    Takes a graph and converts it to or from JSON form
* __Trajan__\
    Algorithm to find SCC, strongly connected connections, in a graph
## Interfaces
* __dw_graph_algorithms__
* __directed_weighted_graph__
* __edge_data__
* __node_data__
* __game_service__
* __geo_location__

## General Description of Methods, Divided by Class 
* __WGraph_Algo__
    * __init(graph g)__\
    initializes a new graph object into the class.
    * __copy()__\
    creates a deep copy of the initialized graph and returns it
    * __isConnected()__\
    checks if there is a way to get from every node to any other node in graph, using Tarjan Class
    * __shortestPath(int src, int dest)__\
    returns the shortest path from one node to the other, if it exists, in the form of a list
    containing all the nodes in the path
    * 	__shortestPathDist(int src, int dest)__\
    finds the shortest path, as in the smallest sum of the distance between nodes according to the edges 
    * 	__save(String path)__\
    saves the init graph in the algo into a file, the output file is in JSON format
    * __load(String path)__\
    loads graph from a file, according designated path only support for JSON formatted files
    * __getGraph()__\
    returns the graph currently loaded into instance

* __DWGraph_DS__
    *  __getNode(int key)__\
    gets a node from the graph, given that the given key is of an existing node in the graph
    *  __getNode(int src, int dest)__\
    gets the edge, if exist between two nodes, src and dest
    *  __addNode(node_data n)__\
    adds a new node to the graph
    *  __connect(int node1,int node2)__\
    create a connection between two nodes, given that the connection doesn't already exist
    *  __edgeSize()__\
    gets how many edges are in the graph
    *  __getMC()__\
    counts how many changes were made to the graph
    *  __getV()__\
    gets all the nodes in the graph
    *  __getE(int node_id)__\
    returns all the connected nodes to the node with given id
    *  __hasEdge(int node1, int node2)__\
    checks if there is a connection between two nodes
    *  __nodeSize()__\
    returns the number of nodes in graph
    *  __removeEdge(int node1, int node2)__\
    deletes the connection between nodes
    *  __removeNode(int key)__\
    deletes the node with given key, and all of its connections in other node
    *  __toString()__\
    return the graph in string form

* __EdgeData__
    * __getSrc()__\
returns the src node key of the edge
    * ___getDest()__\
returns the dest node key of the edge
    * __getWeight()__\
returns the weight of the edge
    * __getInfo()__\
returns the info held on graph
    * __setInfo(String s)__\
sets the info held in graph
    * __getTag()__\
returns current graph tag
    * __setTag(int t)__\
sets current graph tag
    *  __toString()__\
    return the edge in string form

* __NodeData__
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