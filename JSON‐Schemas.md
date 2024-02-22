## Requests
- [Initialize Request](#initialize-request)
- [Apply Request](#apply-request)
- [Gowan's Plot Request](#gowans-plot-request)
- [Locations Plot Request](#locations-plot-request)
- [Median Regressions Plot Request](#median-regressions-plot-request)
- [Plot Image Request](#plot-image-request)
- [Regressions Quality Control Plot Request](#regressions-quality-control-plot-request)
- [Standard Deviation Regressions Plot Request](#standard-deviation-regressions-plot-request)

## Responses


### Initialize Request

JSON schema for the `createAdjustment` function request.

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "title": "Initial Request",
  "description": "Request to initialize an adjustment.",
  "properties": {
    "marker": {
      "type": "object",
      "properties": {
        "unit": {
          "type": "string"
        },
        "id": {
          "type": "integer"
        },
        "name": {
          "type": "string"
        },
        "transformation": {
          "type": "object",
          "properties": {
            "type": {
              "type": "string",
              "default": "BoxCox",
              "enum": [
                "BoxCox",
                "Log10",
                "None"
              ]
            },
            "useOptimal": {
              "type": "boolean",
              "default": true
            }
          }
        }
      },
      "required": [
        "id"
      ]
    },
    "covariateIds": {
      "type": "array",
      "items": {
        "type": "integer"
      }
    },
    "autoSaveDirectory": {
      "type": "string"
    },
    "autoSave": {
      "type": "boolean",
      "default": true
    },
    "autoRestore": {
      "type": "boolean",
      "default": false
    }
  },
  "required": [
    "marker",
    "covariateIds",
    "autoSaveDirectory"
  ]
}
```

### Apply Request

JSON schema for the `applyRequest` function request.

```
{
  3   "$schema": "http://json-schema.org/draft-07/schema#",
  5   "type": "object",
  6   "title": "Apply Request",
      “description”: “Requested options to apply to the data of an adjustment object”,
  7   "required": [
  8     "marker",
  9     "covariateIds",
 10     "primaryCovariate",
 11     "categoricalCovariate",
 12     "locations",
 13     "adjustForLocation",
 14     "binType",
 15     "minimumBinSize",
 16     "filterSmallBins",
 17     "selectedMedianRegression",
 18     "splineMedian",
 19     "selectedSdRegression",
 20     "splineSd",
 21     "tukeyFactor"
 22   ],
 23   "properties": {
 24     "marker": {
 26       "type": "object",
 28       "required": [
 29         "unit",
 30         "id",
 31         "name",
 32         "transformation"
 33       ],
 34       "properties": {
 35         "unit": {
 37           "type": "string",
 40           "examples": [
 41             "umol/L"
 42           ],
 44         },
 45         "id": {
 47           "type": "integer",
53         },
 54         "name": {
 56           "type": "string",
 59           "examples": [
 60             "CRE U"
 61           ],
 63         },
 64         "transformation": {
 66           "type": "object",
 68           "required": [
 69             "type",
 70             "boxCoxLambda",
 71             "optimalLambda",
 72             "useOptimal",
 73             "lambdaRange"
 74           ],
 75           "properties": {
 76             "type": {
 78               "type": "string",
 81               "examples": [
 82                 "None"
 83               ],
 85             },
 86             "boxCoxLambda": {
 88               "type": "number",
 94             },
 95             "optimalLambda": {
 97               "type": "number",
103             },
104             "useOptimal": {
106               "type": "boolean",
108               "default": false,
112             },
113             "lambdaRange": {
115               "type": "array",
117               "items": {
119                 "type": "number",
122                 "examples": [
123                   0.025,
124                   0.975
125                 ]
126               }
127             }
128           }
129         }
130       }
131     },
132     "covariateIds": {
134       "type": "array",
136       "items": {
138         "type": "integer",
145       }
146     },
147     "primaryCovariate": {
149       "type": "object",
151       "required": [
152         "id",
153         "name",
154         "transformation"
155       ],
156       "properties": {
157         "id": {
159           "type": "integer",
165         },
166         "name": {
168           "type": "string",
170           "default": "",
171           "examples": [
172             "Age (yr)"
173           ],
175         },
176         "transformation": {
178           "type": "object",
180           "required": [
181             "type",
182             "boxCoxLambda",
183             "optimalLambda",
184             "useOptimal",
185             "lambdaRange"
186           ],
187           "properties": {
188             "type": {
190               "type": "string",
192               "default": "",
197             },
198             "boxCoxLambda": {
200               "type": "number",
206             },
207             "optimalLambda": {
209               "type": "number",
215             },
216             "useOptimal": {
218               "type": "boolean",
220               "default": false,
224             },
225             "lambdaRange": {
227               "type": "array",
239             }
240           }
241         }
242       }
243     },
244     "categoricalCovariate": {
246       "type": "object",
248       "required": [
249         "options",
250         "id",
251         "name"
252       ],
253       "properties": {
254         "options": {
256           "type": "array",
258           "items": {
260             "type": "string",
262             "default": "",
263             "examples": [
264               "Male",
265               "Female"
266             ],
268           }
269         },
270         "id": {
272           "type": "integer",
274           "default": 0,
275           "examples": [
276             4
277           ]
278         },
279         "name": {
281           "type": "string",
288         }
289       }
290     },
291     "locations": {
293       "type": "array",
311     },
312     "adjustForLocation": {
314       "type": "boolean",
316       "default": false,
320     },
321     "binType": {
323       "type": "string",
325       "default": "Moving",
330     },
331     "minimumBinSize": {
333       "type": "integer",
335       "default": 
336       "examples": [
337         120
338       ]
339     },
340     "filterSmallBins": {
342       "type": "boolean",
344       "default": true(?),
348     },
349     "selectedMedianRegression": {
351       "type": "object",
353       "required": [
354         "Male",
355         "Female"
356       ],
357       "properties": {
358         "Male": {
360           "type": "string",
362           "default": "Quintic",
367         },
368         "Female": {
370           "type": "string",
372           "default": "Quintic",
377         }
378       }
379     },
380     "splineMedian": {
382       "type": "boolean",
384       "default": false,
388     },
389     "selectedSdRegression": {
391       "type": "object",
393       "required": [
394         "Male",
395         "Female"
396       ],
397       "properties": {
398         "Male": {
400           "type": "string",
402           "default": "Quintic",
407         },
408         "Female": {
410           "type": "string",
412           "default": "Quintic",
417         }
418       }
419     },
420     "splineSd": {
422       "type": "boolean",
424       "default": false,
428     },
429     "tukeyFactor": {
431       "type": "integer",
433       "default": 2,
437     }
438   }
439 }
```

### Gowan's Plot Request

JSON schema for the `generateGowansPlot` function request.

```

```

### Locations Plot Request

JSON schema for the `generateLocationsPlot` function request.

```

```

### Median Regressions Plot Request

JSON schema for the `generateMedianRegressionsPlot` function request.

```

```

### Plot Image Request

JSON schema for the `generatePlotImage` function request.

```

```

### Regressions Quality Control Plot Request

JSON schema for the `generateRegressionsQualityControlPlot` function request.

```

```

### Standard Deviation Regressions Plot Request

JSON schema for the `generateStandardDeviationRegressionsPlot` function request.

```

```

