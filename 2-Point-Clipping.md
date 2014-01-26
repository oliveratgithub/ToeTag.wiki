Clipping a brush against a plane is a great way to get it to look exactly the way you want it to. ToeTag supports this but it’s not entirely obvious how since none of it is on the main UI.

* [Creating a Clipping Plane](./2-Point-Clipping#wiki-creating-a-clipping-plane)
* [Clipping](./2-Point-Clipping#wiki-creating-a-clipping-plane)
* [Reverse Clipping](./2-Point-Clipping#wiki-reverse-clipping)
* [Splitting](./2-Point-Clipping#wiki-splitting)

## Creating a Clipping Plane
To create a clipping plane, move to the spot in the 2D viewport where you want the clipping to take place and hold down `CMD` + `OPTION` and `LEFT MOUSE CLICK` + `DRAG` the mouse. You will see a red line appear like this:

![ToeTag Creating a Clipping Plange](images/tutorials/clipping/clipping01.png)

The red line shows you where the clipping plane is in the world space and the smaller red line indicates the normal of that plane. The normal indicates the side of the plane that the clipping will take place on. Meaning, if you execute a straight forward clip then anything in front of the plane will get clipped away.

*Note that clipping will only happen to the brushes you have selected.*

## Clipping
Once you have your clipping plane in place, hit ENTER. You’ll get something like this:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=1gyIRyFwbOk" target="_blank"><img src="http://img.youtube.com/vi/1gyIRyFwbOk/0.jpg" 
alt="ToeTag Quake 1 Level Editor for OS X - Brush Clipping" width="480" height="360" border="10" /></a>

## Reverse Clipping
If you made a mistake and drew the line the wrong direction, instead of redrawing it just hold down OPTION while pressing ENTER. That will force the clip to happen on the opposite side of the plane instead. Like this:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=4AyFig6TSRk" target="_blank"><img src="http://img.youtube.com/vi/4AyFig6TSRk/0.jpg" 
alt="ToeTag Quake 1 Level Editor for OS X - Normal Rotation Tutorial" width="480" height="360" border="10" /></a>

## Splitting
One last thing you can do with a clipping plane is split a brush. This will give you 2 new brushes in place of your old one. To split, just hold down CTRL while pressing ENTER.

You’ll get something like this:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=4OBdqYygnz8" target="_blank"><img src="http://img.youtube.com/vi/4OBdqYygnz8/0.jpg" 
alt="ToeTag Quake 1 Level Editor for OS X - Brush Splitting" width="480" height="360" border="10" /></a>

***
[← Tutorials](Tutorials)