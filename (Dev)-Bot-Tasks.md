## Developers
Every bot has a **BotTaskMaster**, depending on its class. A new instance of it is created every time the bot changes its class.

The **BotTaskMaster** is responsible for passing the currently pressed buttons, the movement vector and the look at angle to the Bot. It either runs a specific **BotTask** or otherwise the default common task (which should be simply running around to a specific point on the map).