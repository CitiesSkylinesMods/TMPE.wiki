# Symptom

* No audio from Cities: Skylines

# Cause

* Sound settings
* [Nemo the fish app (Nahimic 2)](https://steamcommunity.com/app/255710/discussions/0/1649919326323114881/)
* Lots of other things - see [this discussion on Steam](https://steamcommunity.com/app/255710/discussions/0/135511027320265206/)

# Solutions

First check you don't have an app called `Nahimic 2` (or similar) running. It breaks audio in some Unity games; uninstall it.

Next, check the following:

* Go in to game options and check sound settings
* Check your mods, particularly Ambient Sounds Tuner
* Note that while game is paused, audio stops

Other things:

* Make sure sound drivers are up-to-date: Go in to system information, find the sound drivers and you can update drivers in there.
* For Alienware machines, the problem is often the Alienware Sound Center app; open task manager and kill the sound center processes.
* Asus Sonic Studio 3 can cause problems; try disabling it.

# Fixed?

If not, consult the internet - this is clearly not a TM:PE problem.

Other issues? See: [[Troubleshooting]]