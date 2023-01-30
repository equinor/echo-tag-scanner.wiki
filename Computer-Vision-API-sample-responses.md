# Read sample response

```
{
    "status": "succeeded",
    "createdDateTime": "2023-01-27T10:45:12Z",
    "lastUpdatedDateTime": "2023-01-27T10:45:12Z",
    "analyzeResult": {
        "version": "3.0.0",
        "readResults": [
            {
                "page": 1,
                "angle": 0.6538,
                "width": 673,
                "height": 899,
                "unit": "pixel",
                "language": "en",
                "lines": [
                    {
                        "boundingBox": [
                            105,
                            444,
                            456,
                            448,
                            455,
                            498,
                            105,
                            494
                        ],
                        "text": "52-LD-5173",
                        "words": [
                            {
                                "boundingBox": [
                                    162,
                                    445,
                                    454,
                                    450,
                                    455,
                                    498,
                                    162,
                                    496
                                ],
                                "text": "52-LD-5173",
                                "confidence": 0.828
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```




# OCR Sample Response

```{
    "language": "en",
    "textAngle": 0,
    "orientation": "Up",
    "regions": [
        {
            "boundingBox": "79,25,83,69",
            "lines": [
                {
                    "boundingBox": "81,25,80,17",
                    "words": [
                        {
                            "boundingBox": "81,25,80,17",
                            "text": "R-70JF002C"
                        }
                    ]
                },
                {
                    "boundingBox": "131,45,27,9",
                    "words": [
                        {
                            "boundingBox": "131,45,27,9",
                            "text": "R-F02"
                        }
                    ]
                },
                {
                    "boundingBox": "130,57,28,9",
                    "words": [
                        {
                            "boundingBox": "130,57,28,9",
                            "text": "R-F02"
                        }
                    ]
                },
                {
                    "boundingBox": "79,73,83,9",
                    "words": [
                        {
                            "boundingBox": "79,73,83,9",
                            "text": "IR-8SEL402A-507)"
                        }
                    ]
                },
                {
                    "boundingBox": "79,85,83,9",
                    "words": [
                        {
                            "boundingBox": "79,85,83,9",
                            "text": "(R.ssEL'0iE.s07i"
                        }
                    ]
                }
            ]
        }
    ]
}
```

