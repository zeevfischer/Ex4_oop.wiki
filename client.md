## client
The client was created by AchiyaZigi  
The client is our connection to the server where we can get and read the data(pokemons, graph and agents)  
in short the client in this Computer network  
### Client functions:
* start_connection - initilaize the connection with the server  
* __send_message - used by the client to communicate with the server
* get_agents - returns: json str of agents
* add_agent - adding the agent to the graph with its information  
* get_graph - getting the stage graph
* get_info - returns the current game info including (moves,grade,id,graph,... and more)  
* get_pokemons - returns the current pokemons state as json str  
* is_running -  returns 'true' (as str) if the game is still running and False if not  
* time_to_end - returns time to end in mili-seconds str.  
* start - use start to run the game  
* stop - use stop to end the game and upload results  
* move - activate all valid choose_next_edge calls  
* choose_next_edge -  choosing the next destination for a specific agent  
* log_in - used to enter the author id to the server log  
* stop_connection - use it to close the connection 'gracefully'  

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_tj4IXrqridiRU7zvury3rRW9qlXnBTD0dQ&usqp=CAU" alt="" width="400" height="400">

