![image](https://github.com/user-attachments/assets/4612f4d3-4f8b-4fa4-a314-35e46a519e23)

> root@mmx:/mnt/app/root> export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/mnt/app/armle/usr/lib:/eso/lib:/mnt/app/root/lib-target:/eso/production
> root@mmx:/mnt/app/root> /eso/bin/apps/dmdt gs
> displaymanager reports the following system information:
>  number of displayables: 7
>  number of displays: 2
> display 0:
>  name: display0
>  terminal: main
>  size: 1280 x 640
>  context id: 1
>   16 (DISPLAYABLE_HMI)
>   19 (DISPLAYABLE_MAPVIEWER)
> display 1:
>  name: <error>
>  terminal: <error>
>  size: 0 x 0
>  context id: 70
>   33 (DISPLAYABLE_KOMBI_MAP_VIEW)
> 
> root@mmx:/fs/sdb0> /eso/bin/apps/dmdt gc  
> displaymanager knows 32 contexts:
>  ID: flags:
> -----------------------------------
>  -8    | 1    | NONE
>  -----------------------------------
>   -123 (--)
> 
>  -1    | 1    | NONE
>  -----------------------------------
>   -666 (--)
> 
>  -2    | 1    | NONE
>  -----------------------------------
>   17 (DISPLAYABLE_REAR_VIEW_CAM)
> 
>  -3    | 7    | PERSISTENT | REDRAW
>  -----------------------------------
>   51 (DISPLAYABLE_STREETVIEW)
>   18 (DISPLAYABLE_BROWSER)
>   33 (DISPLAYABLE_KOMBI_MAP_VIEW)
>   23 (DISPLAYABLE_MAP_JUNCTION_VIEW)
>   22 (DISPLAYABLE_MAP_3D_INTERSECTION_VIEW)
>   19 (DISPLAYABLE_MAPVIEWER)
>   16 (DISPLAYABLE_HMI)
> 
>  -4    | 1    | PERSISTENT
>  -----------------------------------
>   47 (DISPLAYABLE_FBAS_1)
> 
>  -5    | 1    | PERSISTENT
>  -----------------------------------
>   48 (DISPLAYABLE_FBAS_2)
> 
>  -6    | 1    | PERSISTENT
>  -----------------------------------
>   49 (DISPLAYABLE_FBAS_3)
> 
>  -10   | 1    | PERSISTENT
>  -----------------------------------
>   -125 (--)
> 
>  -7    | 1    | PERSISTENT
>  -----------------------------------
>   -124 (--)
> 
>  -9    | 1    | PERSISTENT | REDRAW | RELAYOUT
>  -----------------------------------
>   -2 (--)
> 
>  0     | 1    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
> 
>  1     | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   19 (DISPLAYABLE_MAPVIEWER)
> 
>  2     | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   27 (DISPLAYABLE_AMI)
> 
>  3     | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   17 (DISPLAYABLE_REAR_VIEW_CAM)
> 
>  5     | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   50 (DISPLAYABLE_MAP_IN_MAP)
>   19 (DISPLAYABLE_MAPVIEWER)
> 
>  6     | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   22 (DISPLAYABLE_MAP_3D_INTERSECTION_VIEW)
>   19 (DISPLAYABLE_MAPVIEWER)
> 
>  7     | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   23 (DISPLAYABLE_MAP_JUNCTION_VIEW)
>   19 (DISPLAYABLE_MAPVIEWER)
> 
>  8     | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   43 (DISPLAYABLE_DIGITAL_VIDEOPLAYER_1)
> 
>  9     | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   18 (DISPLAYABLE_BROWSER)
> 
>  17    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   56 (DISPLAYABLE_MIRRORLINK)
> 
>  18    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   51 (DISPLAYABLE_STREETVIEW)
> 
>  19    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   39 (DISPLAYABLE_GOOGLE_EARTH)
> 
>  20    | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   50 (DISPLAYABLE_MAP_IN_MAP)
>   39 (DISPLAYABLE_GOOGLE_EARTH)
> 
>  21    | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   22 (DISPLAYABLE_MAP_3D_INTERSECTION_VIEW)
>   39 (DISPLAYABLE_GOOGLE_EARTH)
> 
>  22    | 3    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   23 (DISPLAYABLE_MAP_JUNCTION_VIEW)
>   39 (DISPLAYABLE_GOOGLE_EARTH)
> 
>  12    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   26 (DISPLAYABLE_TV_TUNER)
> 
>  13    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   31 (DISPLAYABLE_TV_VIDEOTEXT)
> 
>  14    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   29 (DISPLAYABLE_TV_AUX1)
> 
>  70    | 1    | NONE
>  -----------------------------------
>   33 (DISPLAYABLE_KOMBI_MAP_VIEW)
> 
>  71    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   59 (DISPLAYABLE_EXTERNAL_SMARTPHONE)
> 
>  26    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   23 (DISPLAYABLE_MAP_JUNCTION_VIEW)
> 
>  27    | 2    | NONE
>  -----------------------------------
>   16 (DISPLAYABLE_HMI)
>   22 (DISPLAYABLE_MAP_3D_INTERSECTION_VIEW)
> ```
> 
> ```
> root@mmx:/eso/bin/apps> /eso/bin/apps/dmdt gs      
> displaymanager reports the following system information:
>  number of displayables: 8
>  number of displays: 2
> display 0:
>  name: display0
>  terminal: main
>  size: 1280 x 640
>  context id: 71
>   16 (DISPLAYABLE_HMI)
>   59 (DISPLAYABLE_EXTERNAL_SMARTPHONE)
> display 1:
>  name: <error>
>  terminal: <error>
>  size: 0 x 0
>  context id: 70
>   33 (DISPLAYABLE_KOMBI_MAP_VIEW)
> ```
> 
> ```
> root@mmx:/eso/bin/apps> /eso/bin/apps/dmdt sc 1 71 
> root@mmx:/eso/bin/apps> /eso/bin/apps/dmdt gs      
> displaymanager reports the following system information:
>  number of displayables: 8
>  number of displays: 2
> display 0:
>  name: display0
>  terminal: main
>  size: 1280 x 640
>  context id: 71
>   16 (DISPLAYABLE_HMI)
>   59 (DISPLAYABLE_EXTERNAL_SMARTPHONE)
> display 1:
>  name: <error>
>  terminal: <error>
>  size: 0 x 0
>  context id: 70
>   33 (DISPLAYABLE_KOMBI_MAP_VIEW)
> ```
> 
> ```
> root@mmx:/eso/bin/apps> /eso/bin/apps/dmdt sc 4 71 
> root@mmx:/eso/bin/apps> /eso/bin/apps/dmdt gs      
> displaymanager reports the following system information:
>  number of displayables: 8
>  number of displays: 2
> display 0:
>  name: display0
>  terminal: main
>  size: 1280 x 640
>  context id: 71
>   16 (DISPLAYABLE_HMI)
>   59 (DISPLAYABLE_EXTERNAL_SMARTPHONE)
> display 1:
>  name: <error>
>  terminal: <error>
>  size: 0 x 0
>  context id: 71
>   16 (DISPLAYABLE_HMI)
>   59 (DISPLAYABLE_EXTERNAL_SMARTPHONE)
> ```

