# Classes
* [[FVSPoint|Documentation#fvspoint]]
* [[DefaultTeam|Documentation#defaultteam]]


## FVSPoint
##### Description
This class is used to regroup all the data concerned to each point in one corresponding object of type FVSPoint.

  * Properties
    * _root_
      * Access Modifier: _`private`_
      * Type : _[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)_
      * Represents the point of the FVS
    * _w_
      * Access Modifier: _`private`_
      * Type: _[double](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * The weight of the point 
    * _isUsed_
      * Access Modifier: _`private`_
      * Type: _[boolean](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * Flag to distinguish already visited points from the rest
  * Constructors
    * #1
      * Parameters
        * _root_
          * Type : _[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)_
          * Represents the point of the FVS
    * #2
      * Parameters
        * _root_
          * Type : _[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)_
          * Represents the point of the FVS
        * _w_
          * Type : _[double](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
          * Custom weight value
  * Methods
    * _getRoot()_
      * Access Modifier: `public`
      * Return type: _[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)_
      * Getter for the attribute _root_
    * _w()_
      * Access Modifier: `public`
      * Return type: _[double](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * Getter for the attribute _w_
    * _setW(double w)_
      * Access Modifier: `public`
      * Return type: `void`
      * Parameters
        * _w_ : the new value for wight to set
      * Setter for the attribute _w_
    * _getIsUsed()_
      * Access Modifier: `public`
      * Return type: _[boolean](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * Getter for the attribute _isUsed_
    * _setIsUsed(boolean val)_
      * Access Modifier: `public`
      * Return type: `void`
      * Parameters
        * _val_ : the new value
      * Setter for the attribute _isUsed_


### DefaultTeam
This class contains all the methods used for implementation of the algorithm. This is the _engine_ class of the application.

* Properties
    * _originalPoints_
      * Access Modifier: _`private`_
      * Type : _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)>_
      * Represents the list of the original points of the FVS
    * _G_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\>_
      * Stores a part of the original points which represent a valid FVS
    * _F_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\>_
      * Stores a part of the original points which should be removed from the set to get a valid FVS
    * _STACK_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\>_
      * FILO used to put back a part of points into `G` so that it stays a valid FVS
  
  * Methods
    * _calculFVS([ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)> points)_
      * Access Modifier: `public`
      * Return type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)>_
      * Parameters:
        * _w_: a set of original points in initial graph
      * Returns a set of points which should be removed from an initial graph to get a valid FVS
    * _fvsListToPointList([ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\> fvsPoints)_
      * Access Modifier: `private`
      * Return type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html)>_
      * Parameters
        * _fvsPoints_ : A list of _[[FVSPoint|Documentation#fvspoint]]_ typed objects
      * Returns a list of [Point](http://docs.oracle.com/javase/7/docs/api/java/awt/Point.html) typed objects corresponding to the root points of the _fvsPoints_'s elements
    * _getDegree([[FVSPoint|Documentation#fvspoint]] p)_
      * Access Modifier: `private`
      * Return type: _[int](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * Parameters
        * _p_ : A point
      * Returns the degree of _p_
    * _neighbour([[FVSPoint|Documentation#fvspoint]] p)_
      * Access Modifier: `private`
      * Return type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\>_
      * Parameters
        * _p_ : A point
      * Returns the list of neighbours of _p_
    * _start()_
      * Access Modifier: `private`
      * Return type: `void`
      * Starts evaluating the APPROXIMATION ALGORITHM FOR THE UNDIRECTED FEEDBACK VERTEX SET PROBLEM
    * _processSemidisjointFound([ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\> points)_
      * Access Modifier: `private`
      * Return type: `void`
      * Parameters
        * _points_ : A list of _[[FVSPoint|Documentation#fvspoint]]_ typed objects
      * Processes the case when semi-disjoint cycle is found
    * _processSemidisjointNotFound([ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\> points)_
      * Access Modifier: `private`
      * Return type: `void`
      * Parameters
        * _points_ : A list of _[[FVSPoint|Documentation#fvspoint]]_ typed objects
      * Processes the case when semi-disjoint cycle cann't be found
    * _updateGraph()_
      * Access Modifier: `private`
      * Return type: `void`
      * Removes points with 0 weight from the _G_ graph and adds them into _F_ and _STACK_
    * _cleanUp()_
      * Access Modifier: `private`
      * Return type: `void`
      * Removes points with 0 neighbor from the graph _G_
    * _isSemidisjointCycle([ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\> points)_
      * Access Modifier: `private`
      * Return type: _[boolean](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
      * Parameters
        * _points_ : A list of _[[FVSPoint|Documentation#fvspoint]]_ typed objects
      * Returns `true` if _points_ represent semi-disjoint cycle, `false` - otherwise
    * _getSemidisjointCycle([[FVSPoint|Documentation#fvspoint]] parent, [[FVSPoint|Documentation#fvspoint]] current, [ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\> path)_
      * Access Modifier: `private`
      * Return type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)\<[[FVSPoint|Documentation#fvspoint]]\>_
      * Parameters
        * _parent_ : The previous point considered while searching for semi-disjoint cycle using DFS
        * _current_ : The current point being considered while searching for semi-disjoint cycle using DFS
        * _path_ : represents sequence of points from the starting point till the _parent_
      * Returns a list(sequence) of [[FVSPoint|Documentation#fvspoint]] typed objects representing semi-disjoint cycle if found, null - otherwise
      * Remarks:
        * Searching algorithm is based on a simple DFS