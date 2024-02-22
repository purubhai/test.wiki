## Posts

### Gets

[Creating a default adjustment](#creating-a-default-adjustment)

### Posts

## Gets

### Creating a default adjustment

```r
createAdjustment('{
    "marker": {
        "id": 100333,
        "transformation": {
            "type": "BoxCox",
            "useOptimal": true
        }
    },
    "connectionString": "driver={SQL Server};server=ROEFDN814Q.mayo.edu;database=CLIR_EXT;uid=TU06469;pwd=[PASSWORD]",
    "autoSaveDirectory": "C:/Users/mcdjork/Source/Workspaces/rData/",
    "autoSave": true,
    "autoRestore": false
}')

loadData()

applyRequest('{
    "primaryCovariate": {
        "id": 5,
        "name": "Age (yr)",
        "transformation": {
            "type": "Log10",
            "useOptimal": true
        }
    },
    "locations": [ 65,66,12,63,5,41,72 ],
    "adjustForLocation": false,
    "binType": "Moving",
    "minimumBinSize": 120,
    "filterSmallBins": true,
    "splineMedian": false,
    "splineSd": false,
    "tukeyFactor": 2.0
}')	
```
