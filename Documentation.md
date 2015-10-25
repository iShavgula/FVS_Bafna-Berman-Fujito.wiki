# Classes
<a class=scroll href=#intro>Intro</a>
<a class=scroll href=#about>About</a>
* [[FVSPoint|FVSPoint]]
* [[DefaultTeam|DefaultTeam]] <a class=scroll href=#about>DefaultTeam</a>


## [](#FVSPoint)FVSPoint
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

### [](#DefaultTeam)DefaultTeam
This class contains all the methods used for implementation of the algorithm. This is the _engine_ class of the application.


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

<section id=intro> … </section>
<section id=about> … </section>

<script type="text/javascript">
document.addEventListener("DOMContentLoaded",function(){for(var c=document.querySelectorAll("a.scroll"),a=c.length,e=/firefox|trident/i.test(navigator.userAgent)?document.documentElement:document.body;a--;)c.item(a).addEventListener("click",function(c){var f,d=e.scrollTop,a=document.getElementById(/[^#]+$/.exec(this.href)[0]).getBoundingClientRect().top,g=e.scrollHeight-window.innerHeight,h=d+a<g?a:g-d,k=function(a){f=f||a;a-=f;var c;var b=a;c=1>(b/=450)?h/2*b*b*b+d:h/2*((b-=2)*b*b+2)+d;e.scrollTop=
c;900>a&&requestAnimationFrame(k)};requestAnimationFrame(k);c.preventDefault()})});
</script>

<script type="text/javascript">
$(document).on("click", "a[href^=#DefaultTeam]", function(e) {
  var id = $(this).attr("href"); // grab the href attribute value

  if($(id).length > 0) {
    // prevents default behavior of links.
    e.preventDefault();

    // trigger scroll
    controller.scrollTo(id);
  }
});
</script>