
## pokemon Game.

On this page we will describe how the game works and explain the main functions that the game activates,
In addition, we will explain how to play the game and what you actually see in the game.
(We will not explain the functions of the GUI class , but we will see pictures that illustrate the game.)

-----
In this game we get data from the game service department,
 for example we get data about : 
* The number of Pokemon trainers.
* The number of Pokemon. 
* The graph on which we will play and more.

# How the game works step by step:

1) When you open the file (Ex2.jar)  (double-click on mouse)
The next window will open:

![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/2.png?raw=20*20)

2) Now there are two options to either close the program by clicking Quit or click Start Game.
When you click Start Game the following window will appear : 

![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/%E2%80%8F%E2%80%8F10.PNG?raw=80*20)
* in this step you need to put you id (need to be 9 number)
and choose a Scenario that you want to play (there are 24 games from 0-23)
After that click Login then the game will run.
3) Now you can see the Pokemon trainers wisely looking after Pokemon on the graph : 

![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/%E2%80%8F%E2%80%8F12.PNG?raw=80*20)
In the picture you can see the graph with the Pokemon trainers ,they are in the shape of a Pokedor. And you can also see the various Pokemon on the graph.
In addition, you can see the time left for the end of the game and the amount of points that the Pokemon trainers have accumulated.
Each Pokemon has a different score, each time the trainer catches a new Pokemon his score increases according to the value of that Pokemon.
### open the game with the cmd:
1) Open the cmd and type the following command : java -jar Ex2.jar 
#### (YOU NEED TO BE ON THE PROJACT FOLDER!!!)

   ![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/%E2%80%8F%E2%80%8F13.PNG?raw=20*20)
    
now the display system will work and you can start playing according to the instructions above.

2) There is another option and that is to run the game directly as follows:
The command must be registered: java -jar Ex2 311111111 12
When the number 311111111 is your ID card and the number 12 is step number 12 after this the game will start directly without a complete display.

![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/%E2%80%8F%E2%80%8F%D7%9C%D7%9B%D7%99%D7%93%D7%94.PNG?raw=true)

----
# Results table:
![](https://github.com/georgekouzi/pokemon_Game/blob/main/src/images/%E2%80%8F%E2%80%8F14.PNG?raw=true)

----
### The main functions in Pokemon_Game CLASS and explanation about them :

1) public void moveAgants(game_service game) - This function moves all our agents to their next destination by the move function- 
	  move function:this function returns a string that contains all the new information of the graph: where each agent should be located, 
	  In addition, it creates new Pokemon in new locations in case agents catch them.
	  We will then update the board (Arena) on the location of the agents and the location of the Pokemon by the functions setAgents and setPokemons.
	  Then, the function will go through all the agents we have in the graph and look for the next target of each agent.
2) public synchronized int chooseNextNode( CL_Agent Agent,game_service game) -This function checks if a route has already been set for the agent and then sends the agent to the next node.
	 If this agent has no Path at all it will send it to the NewPath function 
	 which will set a new Path for it by using different algorithms and send a new node to this agent.
	 In addition this function calculates the estimated waiting time by the formula: the agent's way  divide by agent's speed, equal to the waiting time.
3) 	public synchronized int NewPath(CL_Agent Agent) - In the first step this function will send our Pokemon list in order to update it to a short list of Pokemon that other agents are not looking for.
	 Next we will go over the Pokemon list and look for the shortest path between the Agent and the Pokemons.
	 Since it is not known where the Pokemon is in relation to the agent we will create two lists of the shortest path 
	 and take the longer one which will ensure that we reach the desired node in order to catch the Pokemon.
	 Then we update the agent's path (AgentPath) 
	 and the Pokemon that the agent is on his way to capture.
	 we remove the first node on the sorted path because we do not need the starting node because the agent is already on it.
	 In addition this function calculates the estimated waiting time by the formula: the agent's way  divide by agent's speed, equal to the waiting time. 
4) 	public void PutOnBoard(game_service game) - *In the first step this function will send our Pokemon list in order to update it to a short list of Pokemon that other agents are not looking for.
Next we will go over the Pokemon list and look for the shortest path between the Agent and the Pokemons.
Since it is not known where the Pokemon is in relation to the agent we will create two lists of the shortest path 
and take the longer one which will ensure that we reach the desired node in order to catch the Pokemon.
Then we update the agent's path (AgentPath) 
and the Pokemon that the agent is on his way to capture.
we remove the first node on the sorted path because we do not need the starting node because the agent is already on it.
In addition this function calculates the estimated waiting time by the formula: the agent's way  divide by agent's speed, equal to the waiting time. 
5) public void UntrackedPokemon() - This function allows you to update the list of _Pokemon_data that no agent is yet looking for.
 
6) public void PokemonUpdate(game_service game) - Updated list of all the Pokemon we haven't caught yet 
And sorts them by their score from the big to the small score.
7) 	public void putAgents(game_service game) - This function is used by us for the beginning of the game:
it allows the agents to be placed on the graph.
 we can know the number of agents by read json information of the game.
 We place the agents at the node that closest to the Pokemons.
8) 	public void reade_data(String JsonGraph,String fileName) - This function allows us to write a Json file indicating the graph of the given game service 
and load it with the load function from the DWGraph_AlgoGW class.
  