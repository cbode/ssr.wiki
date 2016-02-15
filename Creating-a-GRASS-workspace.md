### Create a GRASS workspace
GRASS is a little unusual for GIS systems in that it requires you define a workspace before you can interact with datasets.  The workspace requires a projection, a raster resolution, and a spatial extent.  I recommend gathering this data before you start.   

1. Prep.  Choose your bare-earth DEM.  For this example, I will use the 2014 [NCALM](http://ncalm.org) LiDAR flight of the [Angelo Coast Range Reserve](http://angelo.berkeley.edu), Mendocino, CA.  This dataset can be downloaded from [Open Topography.org](http://opentopography.org).  You will have to sign up to request the LAS point cloud.  

Source Raster:  angelo1m2014dem.tif   
Format:  geoTIFF  
Resolution: 1x1 meter  
Projection: UTM, zone 10, datum NAD83  ([EPSG:26910](http://spatialreference.org/ref/epsg/nad83-utm-zone-10n/)).    
Bounding Box  
North: 4403020.5  
South: 4390979.5  
West: 441979.5  
East: 453020.5  

2. Create your GRASS Workspace and Location. The workspace is simply a directory. So at the command line, 
     mkdir /data/grass_workspace   
     cd /data/grass_workspace  
     grass64 -tui  
***
You will be greeted with the lovely GRASS interface.  Follow the instructions, make sure the DATABASE is your current location and then make a name for you new LOCATION.  MAPSET can be blank for creating a new Location. 
     LOCATION:   angelo2014_______________  (enter list for a list of locations)
     MAPSET:     PERMANENT________________  (or mapsets within a location)
     DATABASE: /data/grass_workspace____________________________________________
    >LOCATION <angelo2014> - doesn't exist
    >Would you like to create location <angelo2014> ? (y/n) [y]
***
    >To create a new LOCATION, you will need the following information:
    1. The coordinate system for the database
        x,y (for imagery and other unreferenced data)
        Latitude-Longitude
        UTM
        Other Projection
    2. The zone for the UTM database
       and all the necessary parameters for projections other than
       Latitude-Longitude, x,y, and UTM
    3. The coordinates of the area to become the default region
       and the grid resolution of this region
    4. A short, one-line description or title for the location
    >Do you have all this information? (y/n) [y] 

    >Please specify the coordinate system for location <angelo2014>
    A   x,y
    B   Latitude-Longitude
    C   UTM
    D   Other Projection
    RETURN to cancel
    >C
    >Please enter a one line description for location <angelo2014>
    >Angelo2014 represents the Angelo Coast Range Reserve, Mendocino, CA.  It covers the reserve boundary, and the Fox & Elder Creek watersheds.  
    Do you wish to specify a geodetic datum for this location?(y/n) [y] y
    Please specify datum name
    Enter 'list' for the list of available datums
    or 'custom' if you wish to enter custom parameters
    Hit RETURN to cancel request
    >nad83
***
    Now select Datum Transformation Parameters
    Please think carefully about the area covered by your data
    and the accuracy you require before making your selection.    
    Enter 'list' to see the list of available Parameter sets
    Enter the corresponding number, or <RETURN> to cancel request
    >list
    Number  Details
    ---
    1       Used in whole nad83 region
            (PROJ.4 Params towgs84=0.000,0.000,0.000)
            Default 3-Parameter Transformation (May not be optimum for older datums; use t
his only if no more appropriate options are available.)
    ---
    2       Used in Florida
            (PROJ.4 Params nadgrids=FL)
            Transforms 'Old NAD83' to 'HPGN NAD83'
    ---
    3       Used in Maryland
            (PROJ.4 Params nadgrids=MD)
            Transforms 'Old NAD83' to 'HPGN NAD83'
    ---
    4       Used in Tennessee
            (PROJ.4 Params nadgrids=TN)
            Transforms 'Old NAD83' to 'HPGN NAD83'
    ---
    5       Used in Wisconsin
            (PROJ.4 Params nadgrids=WI)
            Transforms 'Old NAD83' to 'HPGN NAD83'
    ---
    6       Used in Washington - Oregon
            (PROJ.4 Params nadgrids=WO)
            Transforms 'Old NAD83' to 'HPGN NAD83'
    ---
    Now select Datum Transformation Parameters
    Please think carefully about the area covered by your data
    and the accuracy you require before making your selection.
    Enter 'list' to see the list of available Parameter sets
    Enter the corresponding number, or <RETURN> to cancel request
    >1
    Enter Zone: 10
    Southern Hemisphere(y/n) [n] n
***
                         DEFINE THE DEFAULT REGION
                       ====== DEFAULT REGION =======
                       | NORTH EDGE:4403020.5_     |
                       |                           |
            WEST EDGE  |                           |EAST EDGE
            441979.5__ |                           |453020.5__
                       | SOUTH EDGE:4390979.5_     |
                       =============================
           PROJECTION: 1 (UTM)                        ZONE: 10
                             GRID RESOLUTION
                                 East-West:     1_________
                               North-South:     1_________
           AFTER COMPLETING ALL ANSWERS, HIT <ESC><ENTER> TO CONTINUE
                            (OR <Ctrl-C> TO CANCEL)
***
    projection: 1 (UTM)
    zone: 10
      north:       4403020.5
      south:       4390979.5
      east:        453020.5
      west:        441979.5
      e-w res:     1
      n-s res:     1
    total rows: 12041
    total cols: 11041
    total cells: 132,944,681
    Do you accept this region? (y/n) [y] >y
***
    