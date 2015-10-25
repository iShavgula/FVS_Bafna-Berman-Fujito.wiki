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
      * Represents the point of the FVS
    * _G_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[FVSPoint](https://github.com/iShavgula/FVS_Bafna-Berman-Fujito/wiki/Documentation/_edit#fvspoint)>_
      * The weight of the point 
    * _F_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<[[FVSPoint|Documentation#fvspoint]]>_
      * Flag to distinguish already visited points from the rest
    * _STACK_
      * Access Modifier: _`private`_
      * Type: _[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)<<[[FVSPoint|Documentation#fvspoint]]>>_
      * Flag to distinguish already visited points from the rest
  * Constructors
    * #1
      * Parameters
        * _root_
          * Type : _`Point`
          * Represents the point of the FVS
    * #2
      * Parameters
        * _root_
          * Type : _`Point`
          * Represents the point of the FVS
        * _w_
          * Type : _[double](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)_
          * Custom weight value
  * Methods
    * _getRoot()_
      * Access Modifier: `public`
      * Return type: `Point`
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
      * Return type: `boolean`
      * Getter for the attribute _isUsed_
    * _setIsUsed(boolean val)_
      * Access Modifier: `public`
      * Return type: `void`
      * Parameters
        * _val_ : the new value
      * Setter for the attribute _isUsed_