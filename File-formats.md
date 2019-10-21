# File for cross-sections

The following table summarizes the different file formats: 

Format        | Reading | Writing | Extension | Multiple Z(*)
--------------|---------|---------|-----------|-------------
BlueKenue     | X       | X       | *.i3s     | No
shp POINTZ    | X       | X       | *_pts.shp | Yes
shp POLYLINEZ | X       | X       | *.shp     | No
georefC       |         | X       | *.georefC | Yes

(*) Multiple elevations are necessary to define elevation at sediment layer interfaces.

* polignes (**i3s**, **shp**, **georefC**)
    * cross-sections are not necessarily ordered, the hydraulic axis being used to reorder them
    * cross-sections are described in the same direction (left bank to right or vice versa) 
* points (**_pts.shp**)
    * points are sorted to describe cross-sections in the same direction (left bank to right or vice versa)

# File for hydraulic axis
* supported file formats: **shp** or **i2s** 
* a single 2D polyline oriented from upstream to downstream 
* intersects all the cross-sections
* (the hydraulic axis is not considered as a constraint line and can therefore intersect them)

# File for constraint lines
* supported file formats: **shp** or **i2s** 
* constraint lines do not cross them
* constraint lines are oriented in the direction that the hydraulic axis

# File for meshes/surfaces
* supported file formats: **t3s** (BlueKenue), **LandXML** ou **slf** (Telemac)
* only the slf format can contain multiple variables
