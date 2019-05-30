# Symptoms

Any of the following:

* After loading a game, routes are broken
* When altering my roads or rails, routes break
* Stops appearing in weird places
* Unable to remove broken stops

# Causes

When your transport network (roads, rail, etc) changes, or you add/move/remove a station, the game will check any bus, tram, monorail, train and metro routes in the vicinity to see if they are still viable. If not, the game will make a "best guess" decision as to how to alter the route, for example it might route a bus (and bus stops) down a different road. Sometimes this process goes horribly wrong, or no viable alternate route can be found.

# Solutions / Workarounds

Usually moving the stops either side of the broken part of the route will fix the issue:

* Open the transport menu and select the type of transport associated with the broken route
* Choose the 'add stop' tool that you used when initially creating the route
* You can left-click and drag existing stops to move them, this usually updates the route
    * You might need to do this with stops either side of the broken part of the route
* You can delete unwanted stops by right-clicking them

If a route is so horribly broken that it's beyond repair, you can delete it as follows:

* Go in to the public transport info view
* A colorful panel appears showing the different routes and their usage
* Click the magnifying glass for the transport type that's got the problem
* You get a list of routes for that transport type -> delete the broken route

If you have some time, click the image below for a youtube video showing how to deal with broken routes:

[![Fixing routes](http://img.youtube.com/vi/V40FuyQywGs/0.jpg)](http://www.youtube.com/watch?v=V40FuyQywGs)

# Fixed?

If not, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]