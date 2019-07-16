# Welcome to the Project_Galaxy wiki!
Hello everybody, today I want to show You my first "serious" project on Unity3D. This is random generated mini-galaxy, that has 5000 start (11 types), near 9000(2 types) planets and near 10000 satellites.

The galaxy have circle form with radius = 200000 units. All objects were placed in random point.

Stars presented as Unity Particles Systems, but it doesn't emitted any lights because huge performance drop. Stars divided into 11 really-existings types and only 7 can have planets.
![](https://media.licdn.com/dms/image/C5622AQHO70-aaEtJ0g/feedshare-shrink_8192/0?e=1566432000&v=beta&t=_xLGUO6P-NP1erDB37dWGhFFdRL7MQcUT9vKSE5VUh0)
Planets divided into 2 types - earth-type and gas giants. Also only big planets can have satellites.

Every object have it mass, color, name(random generated) and size. Stars turns around the center of galaxy, planets turns around stars and satellites turns around its planets. Physic forces dont simulated in this case. Now I have work on exoplanets detection ( regarding to "Earth zone" rule).
![](https://media.licdn.com/dms/image/C5622AQFWR0edDH_B2A/feedshare-shrink_8192/0?e=1566432000&v=beta&t=9wXc8quztPInr70-OJcbJMvaFupWZ-m4ffj1KqqXPXM)
I also have made C# scripts with UniRX extension (reactive programming). So on my potatoPC (e5410, 4 GB RAM and 8800GTS) I have 35 FPS in builded project.

So, what do You think about this? Do You have any ideas how I can improve this simulation? In future, I want to work on optimization, that will give me a chance to make high-quality visual part.