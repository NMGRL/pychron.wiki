# Location
put your tray map text files in `Pychron/data/.dvc/MetaData/load_holders`

# Database
You also need to add the name of your new tray map to the `LoadHolderTbl` table in your Pychron database


# Format
first line of the load map text file is `shape, dimension`  where `dimension` is the  "radius" when `shape = "circle"`

e.g 
```csv
circle,1.75
-4.8006, 14.4018
0, 14.4018
4.8006, 14.4018
-9.6012, 9.6012
-4.8006, 9.6012
0, 9.6012
4.8006, 9.6012
9.6012, 9.6012
-14.4018, 4.8006
-9.6012, 4.8006
-4.8006, 4.8006
0, 4.8006
4.8006, 4.8006
9.6012, 4.8006
14.4018, 4.8006
-14.4018, 0
-9.6012, 0
-4.8006, 0
0, 0
4.8006, 0
9.6012, 0
14.4018, 0
-14.4018, -4.8006
-9.6012, -4.8006
-4.8006, -4.8006
0, -4.8006
4.8006, -4.8006
9.6012, -4.8006
14.4018, -4.8006
-9.6012, -9.6012
-4.8006, -9.6012
0, -9.6012
4.8006, -9.6012
9.6012, -9.6012
-4.8006, -14.4018
0, -14.4018
4.8006, -14.4018

```