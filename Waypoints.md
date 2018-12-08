A map waypoint system consists of single waypoint nodes with connections to each other.

## Commands

**NOTE: Most of these take the player who was the first to join the server as a reference.**

* pongbot_waypoint_createnode

`Creates a new node at current position.`

* pongbot_waypoint_connectnode1

`Selects a node for connection with another node.`

* pongbot_waypoint_connectnode2

`Connects previously selected node with this node.`

* pongbot_waypoint_biconnect

`Toggles automatic bidirectional node connecting (one-way (default) vs two-way connections)`

* pongbot_waypoint_clearnodes

`Removes all nodes from map`

* pongbot_waypoint_clearnode

`Removes closest node & all the connections to it`

* pongbot_waypoint_clearnodeto

`Clears all connections from this node to other nodes`

* pongbot_waypoint_debug

`Toggle visualization of nodes & connections through visible beams`

* pongbot_waypoint_save

`Saves current waypoint system`

* pongbot_waypoint_load

`Loads existing waypoint system`