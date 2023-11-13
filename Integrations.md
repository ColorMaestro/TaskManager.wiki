TaskManager includes serveral integrations - if needed plugin is loaded on the server, TaskManager will automatically execute an action to it.

### DecentHolograms
[DecentHolograms](https://www.spigotmc.org/resources/decentholograms-1-8-1-20-1-papi-support-no-dependencies.96927/) is plugin which can create holograms in world. In TaskManager it's used to render task lists of players at place which they select with `/establish` command. This command is used for creating holograms on actual position of player during time of execution. There's always up to one hologram per player, so repetitive invokation causes teleporting of hologram to new position in the world. Holograms are updated automatically as there are changes in tasks.

### Discord
Sometimes it's worth to know a piece of information also when you are not online on minecraft server. For this purpose [Discord JDA](https://github.com/DV8FromTheWorld/JDA) library is used to communicate with discord. Notification is send to related members' discord as direct messages if they are not online on server. This feature in built-in thus doesn't need any extra plugin to make it work. The only thing you need to do is to set up token in plugin's config file. However, first you need to have some discord application with bot created. There's a lot of tutorials for this on the internet.

Notification is sent in these situations:

- Adding new task
- Assigning prepared task
- Finishing task
- Approving task
- Returning task
- Transferring task

### Dynmap
Plugin [Dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/) provides real time web-based map system, where you can see world from different perspectives. Dynmap gives possibility to add various markers on the map. TaskManager uses this opportunity to add markers which show locations where are tasks in progress (orange flag) or finished (green flag). Markers are hidden by default so everytime you access the map in browser you need to turn them on in the menu in upper left corner.