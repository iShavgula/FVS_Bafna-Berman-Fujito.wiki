# Classes
* [[FVSPoint|Documentation#fvspoint]]
* [[DefaultTeam|Documentation#defaultteam]]


## FVSPoint
##### Description
This class is used to regroup all the data concerned to each point in one corresponding object of type FVSPoint.

  * Properties
    * _root_
      * Access Modifier: `private`
      * Type : `Point`
      * Represents the point of the FVS
    * _w_
      * Access Modifier: `private`
      * Type: `double`
      * The weight of the point 
    * _isUsed_
      * Access Modifier: `private`
      * Type: `boolean`
      * Flag to distinguish already visited points from the rest
  * Constructors
    * #1
      * Parameters
        * _root_
          * Type : `Point`
          * Represents the point of the FVS
    * #2
      * Parameters
        * _root_
          * Type : `Point`
          * Represents the point of the FVS
        * _w_
          * Type : `double`
          * Custom weight value
  * Methods
    * _getRoot()_
      * Access Modifier: `public`
      * Return type: `Point`
      * Getter for the attribute _root_
    * _w()_
      * Access Modifier: `public`
      * Return type: `double`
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

### DefaultTeam
This class contains all the methods used for implementation of the algorithm. This is the _engine_ class of the application.


* Properties
    * _originalPoints_
      * Access Modifier: `private`
      * Type : `<[ArrayList](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html)>`
      * Represents the point of the FVS
    * _G_
      * Access Modifier: `private`
      * Type: `double`
      * The weight of the point 
    * _F_
      * Access Modifier: `private`
      * Type: `boolean`
      * Flag to distinguish already visited points from the rest
    * _STACK_
      * Access Modifier: `private`
      * Type: `boolean`
      * Flag to distinguish already visited points from the rest
  * Constructors
    * #1
      * Parameters
        * _root_
          * Type : `Point`
          * Represents the point of the FVS
    * #2
      * Parameters
        * _root_
          * Type : `Point`
          * Represents the point of the FVS
        * _w_
          * Type : `double`
          * Custom weight value
  * Methods
    * _getRoot()_
      * Access Modifier: `public`
      * Return type: `Point`
      * Getter for the attribute _root_
    * _w()_
      * Access Modifier: `public`
      * Return type: `double`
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