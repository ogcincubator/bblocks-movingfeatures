
# Moving Feature Schema (Schema)

`ogc.geo.moving-features.schema` *v1.0*

A Moving Feature profile of OGC FG-JSON based on MF-JSON moving features model - but with explicit reuse of common components.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

## Moving Features Schema 

Profile of OGC FG-JSON supporting the OGC Moving Features specification.

Refactored to have explicit re-use of compatible sub-schemas and modernised JSON schema syntax.

### Differences

#### modernisation to draft/2020-12/schema
- #defintions -> #$defs
- added $anchors for each definition

#### force visibility of interoperability with FG-JSON

If FG-JSON is used then standardised libraries for handling crs and feature types can be used - provided clients can identify, which they cant from duplicative content. 

MF redefines many properties in FG-JSON - by predating it - so we force validation and transparency of compatibility using:

```json lines
 "allOf": [
    {
      "$ref": "bblocks://ogc.geo.json-fg.featureCollection-lenient"
    },
    {
      "oneOf": [
        {
          "$ref": "#/$defs/movingFeatureCollection"
        }
      ]
    }
  ],
```

#### incompatibility with FG-JSON "time"

The only fundamental incompatibility is the "time" element - FG-JSON uses an embedded "interval" whereas MF only allows intervals

```json lines
"time":  [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:20:58Z"
        ]
```

```json lines
"time": {
        "interval": [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:20:58Z"
        ]
      }
```


in the schema time is replaced with the standard building block:

"time": {
      "$ref": "bblocks://ogc.geo.json-fg.time",
      "$anchor": "time"
    },


#### flexibility for enums vs. uris

not all processors respect "format": "uri" - meaning "oneOf" fails with string Enum values such as 
```
"oneOf": [
        {
          "type": "string",
          "enum": [
            "Discrete",
            "Step",
            "Linear",
            "Quadratic",
            "Cube"
          ],
          "default": "Linear"
        },
        {
          "type": "string",
          "format": "uri"
        }
      ],
```
-> replaced with "anyOf"

- TBD further refine with the OGC iri-or-curie pattern 

#### Z-time 

there is no support for timezone offsets - FG-JSON uses Z time only.

(examples updated)
## Examples

### Fish route
A path a fish might swim in variable ocean currents, with calculated speeds
#### json
```json
{
  "id": "95013d39-3654-46cf-8f2e-5016d3fa67ea",
  "type": "FeatureCollection",
  "bbox": [
    151.32,
    -33.825,
    151.365,
    -33.81
  ],
  "time": {
    "interval": [
      "2025-08-14T01:00:00Z",
      "2025-08-14T01:20:58Z"
    ]
  },
  "coordRefSystem":  "urn:ogc:def:crs:OGC:1.3:CRS84",
  "tempRefSys": "https://www.opengis.net/def/uom/ISO-8601/0/Gregorian",
  "created": "2025-09-07T22:50:17.962580-06:00",
  "features": [
    {
      "id": "UUAV-0003",
      "type": "Feature",
      "time": {
        "interval": [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:20:58Z"
        ]
      },
      "bbox": [
        151.32,
        -33.825,
        151.365,
        -33.81
      ],
      "temporalGeometry": {
        "type": "MovingPoint",
        "datetimes": [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:10:00Z",
          "2025-08-14T01:20:00Z",
          "2025-08-14T01:20:58Z"
        ],
        "coordinates": [
          [
            151.32,
            -33.825
          ],
          [
            151.34149120514186,
            -33.81791749078781
          ],
          [
            151.36294870773798,
            -33.81076890794043
          ],
          [
            151.365,
            -33.81
          ]
        ],
        "interpolation": "Linear",
        "base": null,
        "orientations": [
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              68.45964641256805
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              68.24799308123771
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              66.00882722346367
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              65.79660956320225
            ]
          }
        ]
      },
      "temporalProperties": [
        {
          "datetimes": [
            "2025-08-14T01:00:01Z",
            "2025-08-14T01:10:00Z",
            "2025-08-14T01:20:00Z",
            "2025-08-14T01:20:58Z"
          ],
          "S_u_current_mps": {
            "type": "Measure",
            "values": [
              -0.030755944550037384,
              -0.030755944550037384,
              -0.030755944550037384,
              -0.030755944550037384
            ],
            "interpolation": "Linear"
          },
          "S_v_current_mps": {
            "type": "Measure",
            "values": [
              -0.02693667635321617,
              -0.02693667635321617,
              -0.02693667635321617,
              -0.02693667635321617
            ],
            "interpolation": "Linear"
          },
          "S_effective_speed_mps": {
            "type": "Measure",
            "values": [
              3.5625583312758726,
              3.562508818392011,
              3.5620167442133086,
              3.574171323646784
            ],
            "interpolation": "Linear"
          }
        }
      ],
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            151.32,
            -33.825
          ],
          [
            151.34149120514186,
            -33.81791749078781
          ],
          [
            151.36294870773798,
            -33.81076890794043
          ],
          [
            151.365,
            -33.81
          ]
        ]
      },
      "properties": {
       "description": "a hypothetical fish going for a hypothetical swim in 2D"
      }
    }
  ]
}

```

#### jsonld
```jsonld
{
  "@context": [
    {
      "mydata": "http://example.com/datasets/"
    },
    "https://ogcincubator.github.io/bblocks-movingfeatures/build/annotated/geo/moving-features/schema/context.jsonld"
  ],
  "id": "95013d39-3654-46cf-8f2e-5016d3fa67ea",
  "type": "FeatureCollection",
  "bbox": [
    151.32,
    -33.825,
    151.365,
    -33.81
  ],
  "time": {
    "interval": [
      "2025-08-14T01:00:00Z",
      "2025-08-14T01:20:58Z"
    ]
  },
  "coordRefSystem": "urn:ogc:def:crs:OGC:1.3:CRS84",
  "tempRefSys": "https://www.opengis.net/def/uom/ISO-8601/0/Gregorian",
  "created": "2025-09-07T22:50:17.962580-06:00",
  "features": [
    {
      "id": "UUAV-0003",
      "type": "Feature",
      "time": {
        "interval": [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:20:58Z"
        ]
      },
      "bbox": [
        151.32,
        -33.825,
        151.365,
        -33.81
      ],
      "temporalGeometry": {
        "type": "MovingPoint",
        "datetimes": [
          "2025-08-14T01:00:00Z",
          "2025-08-14T01:10:00Z",
          "2025-08-14T01:20:00Z",
          "2025-08-14T01:20:58Z"
        ],
        "coordinates": [
          [
            151.32,
            -33.825
          ],
          [
            151.34149120514186,
            -33.81791749078781
          ],
          [
            151.36294870773798,
            -33.81076890794043
          ],
          [
            151.365,
            -33.81
          ]
        ],
        "interpolation": "Linear",
        "base": null,
        "orientations": [
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              68.45964641256805
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              68.24799308123771
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              66.00882722346367
            ]
          },
          {
            "scales": [
              1,
              1,
              1
            ],
            "angles": [
              0,
              0,
              65.79660956320225
            ]
          }
        ]
      },
      "temporalProperties": [
        {
          "datetimes": [
            "2025-08-14T01:00:01Z",
            "2025-08-14T01:10:00Z",
            "2025-08-14T01:20:00Z",
            "2025-08-14T01:20:58Z"
          ],
          "S_u_current_mps": {
            "type": "Measure",
            "values": [
              -0.030755944550037384,
              -0.030755944550037384,
              -0.030755944550037384,
              -0.030755944550037384
            ],
            "interpolation": "Linear"
          },
          "S_v_current_mps": {
            "type": "Measure",
            "values": [
              -0.02693667635321617,
              -0.02693667635321617,
              -0.02693667635321617,
              -0.02693667635321617
            ],
            "interpolation": "Linear"
          },
          "S_effective_speed_mps": {
            "type": "Measure",
            "values": [
              3.5625583312758726,
              3.562508818392011,
              3.5620167442133086,
              3.574171323646784
            ],
            "interpolation": "Linear"
          }
        }
      ],
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            151.32,
            -33.825
          ],
          [
            151.34149120514186,
            -33.81791749078781
          ],
          [
            151.36294870773798,
            -33.81076890794043
          ],
          [
            151.365,
            -33.81
          ]
        ]
      },
      "properties": {
        "description": "a hypothetical fish going for a hypothetical swim in 2D"
      }
    }
  ]
}
```

#### ttl
```ttl
@prefix : <https://w3id.org/ogc/movingfeatures#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix geojson: <https://purl.org/geojson/vocab#> .
@prefix mf: <https://w3id.org/ogc/movingfeatures/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix time: <http://www.w3.org/2006/time#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<https://w3id.org/ogc/movingfeatures/prism/UUAV-0003> a geojson:Feature ;
    dcterms:time [ dcterms:timehasTime ( "2025-08-14T01:00:00Z" "2025-08-14T01:20:58Z" ) ] ;
    geojson:bbox ( 1.5132e+02 -3.3825e+01 1.51365e+02 -3.381e+01 ) ;
    geojson:geometry [ a geojson:LineString ;
            geojson:coordinates ( ( 1.5132e+02 -3.3825e+01 ) ( 1.513415e+02 -3.381792e+01 ) ( 1.513629e+02 -3.381077e+01 ) ( 1.51365e+02 -3.381e+01 ) ) ] ;
    :description "a hypothetical fish going for a hypothetical swim in 2D" ;
    mf:hasTemporalGeometry [ a mf:MovingPoint ;
            geojson:coordinates ( ( 1.5132e+02 -3.3825e+01 ) ( 1.513415e+02 -3.381792e+01 ) ( 1.513629e+02 -3.381077e+01 ) ( 1.51365e+02 -3.381e+01 ) ) ;
            mf:datetimes ( "2025-08-14T01:00:00+00:00"^^xsd:dateTime "2025-08-14T01:10:00+00:00"^^xsd:dateTime "2025-08-14T01:20:00+00:00"^^xsd:dateTime "2025-08-14T01:20:58+00:00"^^xsd:dateTime ) ;
            mf:interpolation "Linear"^^xsd:string ;
            mf:orientations [ :angles 0,
                        6.824799e+01 ;
                    :scales 1 ],
                [ :angles 0,
                        6.579661e+01 ;
                    :scales 1 ],
                [ :angles 0,
                        6.845965e+01 ;
                    :scales 1 ],
                [ :angles 0,
                        6.600883e+01 ;
                    :scales 1 ] ] ;
    mf:hasTemporalProperty [ :S_effective_speed_mps [ a <http://www.opengis.net/def/param/Measure> ;
                    mf:interpolation "Linear"^^xsd:string ;
                    mf:values ( 3.562558e+00 3.562509e+00 3.562017e+00 3.574171e+00 ) ] ;
            :S_u_current_mps [ a <http://www.opengis.net/def/param/Measure> ;
                    mf:interpolation "Linear"^^xsd:string ;
                    mf:values ( -3.075594e-02 -3.075594e-02 -3.075594e-02 -3.075594e-02 ) ] ;
            :S_v_current_mps [ a <http://www.opengis.net/def/param/Measure> ;
                    mf:interpolation "Linear"^^xsd:string ;
                    mf:values ( -2.693668e-02 -2.693668e-02 -2.693668e-02 -2.693668e-02 ) ] ;
            mf:datetimes ( "2025-08-14T01:00:01+00:00"^^xsd:dateTime "2025-08-14T01:10:00+00:00"^^xsd:dateTime "2025-08-14T01:20:00+00:00"^^xsd:dateTime "2025-08-14T01:20:58+00:00"^^xsd:dateTime ) ] .

[] time: [ :interval "2025-08-14T01:00:00Z",
                "2025-08-14T01:20:58Z" ] ;
    geojson:bbox ( 1.5132e+02 -3.3825e+01 1.51365e+02 -3.381e+01 ) ;
    :coordRefSystem "urn:ogc:def:crs:OGC:1.3:CRS84" ;
    :created "2025-09-07T22:50:17.962580-06:00" ;
    :features <https://w3id.org/ogc/movingfeatures/prism/UUAV-0003> ;
    :id "95013d39-3654-46cf-8f2e-5016d3fa67ea" ;
    :type "FeatureCollection" ;
    mf:hasTRS <https://www.opengis.net/def/uom/ISO-8601/0/Gregorian> .


```


### parametric properties snipped
#### json
```json
{
  "datetimes": [
    "2025-08-14T01:00:01Z",
    "2025-08-14T01:10:00Z",
    "2025-08-14T01:20:00Z",
    "2025-08-14T01:20:58Z"
  ],
  "S_u_current_mps": {
    "type": "Measure",
    "values": [
      -0.030755944550037384,
      -0.030755944550037384,
      -0.030755944550037384,
      -0.030755944550037384
    ],
    "interpolation": "Linear"
  },
  "S_v_current_mps": {
    "type": "Measure",
    "values": [
      -0.02693667635321617,
      -0.02693667635321617,
      -0.02693667635321617,
      -0.02693667635321617
    ],
    "interpolation": "Linear"
  },
  "S_effective_speed_mps": {
    "type": "Measure",
    "values": [
      3.5625583312758726,
      3.562508818392011,
      3.5620167442133086,
      3.574171323646784
    ],
    "interpolation": "Linear"
  }
}

```

#### jsonld
```jsonld
{
  "@context": [
    {
      "mydata": "http://example.com/datasets/"
    },
    "https://ogcincubator.github.io/bblocks-movingfeatures/build/annotated/geo/moving-features/schema/context.jsonld"
  ],
  "datetimes": [
    "2025-08-14T01:00:01Z",
    "2025-08-14T01:10:00Z",
    "2025-08-14T01:20:00Z",
    "2025-08-14T01:20:58Z"
  ],
  "S_u_current_mps": {
    "type": "Measure",
    "values": [
      -0.030755944550037384,
      -0.030755944550037384,
      -0.030755944550037384,
      -0.030755944550037384
    ],
    "interpolation": "Linear"
  },
  "S_v_current_mps": {
    "type": "Measure",
    "values": [
      -0.02693667635321617,
      -0.02693667635321617,
      -0.02693667635321617,
      -0.02693667635321617
    ],
    "interpolation": "Linear"
  },
  "S_effective_speed_mps": {
    "type": "Measure",
    "values": [
      3.5625583312758726,
      3.562508818392011,
      3.5620167442133086,
      3.574171323646784
    ],
    "interpolation": "Linear"
  }
}
```

#### ttl
```ttl
@prefix : <https://w3id.org/ogc/movingfeatures#> .
@prefix mf: <https://w3id.org/ogc/movingfeatures/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] :S_effective_speed_mps [ :type "Measure" ;
            mf:interpolation "Linear"^^xsd:string ;
            mf:values ( 3.562558e+00 3.562509e+00 3.562017e+00 3.574171e+00 ) ] ;
    :S_u_current_mps [ :type "Measure" ;
            mf:interpolation "Linear"^^xsd:string ;
            mf:values ( -3.075594e-02 -3.075594e-02 -3.075594e-02 -3.075594e-02 ) ] ;
    :S_v_current_mps [ :type "Measure" ;
            mf:interpolation "Linear"^^xsd:string ;
            mf:values ( -2.693668e-02 -2.693668e-02 -2.693668e-02 -2.693668e-02 ) ] ;
    mf:datetimes ( "2025-08-14T01:00:01+00:00"^^xsd:dateTime "2025-08-14T01:10:00+00:00"^^xsd:dateTime "2025-08-14T01:20:00+00:00"^^xsd:dateTime "2025-08-14T01:20:58+00:00"^^xsd:dateTime ) .


```

## Schema

```yaml
$schema: http://json-schema.org/draft/2020-12/schema
$id: http://www.opengis.net/spec/movingfeatures/json/1.0/prism/MF-JSON_Prism.schema.json
title: OGC Moving Feature JSON Prism schema
$defs:
  nullableString:
    oneOf:
    - type: 'null'
    - type: string
    $anchor: nullableString
  dateTimeValue:
    description: A date-time value as ISO 8601 string or a numeric epoch (e.g., milliseconds).
    oneOf:
    - type: string
    - type: number
    $anchor: dateTimeValue
  linkObject:
    type: object
    required:
    - href
    - type
    properties:
      href:
        type: string
        format: uri
      type:
        type: string
    additionalProperties: false
    $anchor: linkObject
  temporalGeometry:
    title: TemporalGeometry Object
    oneOf:
    - $ref: '#/$defs/temporalPrimitiveGeometry'
    - $ref: '#/$defs/temporalComplexGeometry'
    $anchor: temporalGeometry
  temporalProperties:
    title: TemporalProperties Object
    oneOf:
    - type: 'null'
    - type: array
      minItems: 1
      items:
        $ref: '#/$defs/parametricValues'
    $anchor: temporalProperties
  coordRefSys:
    $ref: https://beta.schemas.opengis.net/json-fg/coordrefsys.json
    $anchor: coordRefSys
  tempRefSys:
    $ref: https://beta.schemas.opengis.net/json-fg/coordrefsys.json
    $anchor: tempRefSys
  movingFeature:
    title: MovingFeature object in a MF-JSON Prism
    type: object
    required:
    - type
    - temporalGeometry
    properties:
      temporalGeometry:
        $ref: '#/$defs/temporalGeometry'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTemporalGeometry
        x-jsonld-type: '@id'
        x-jsonld-container: '@set'
      coordRefSys:
        $ref: '#/$defs/coordRefSys'
      tempRefSys:
        $ref: '#/$defs/tempRefSys'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTRS
        x-jsonld-type: '@id'
      temporalProperties:
        $ref: '#/$defs/temporalProperties'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTemporalProperty
        x-jsonld-type: '@id'
        x-jsonld-container: '@set'
    $anchor: movingFeature
  movingFeatureCollection:
    title: MovingFeatureCollection object in a MF-JSON Prism
    type: object
    required:
    - type
    - features
    properties:
      type:
        type: string
        enum:
        - FeatureCollection
      features:
        type: array
        items:
          allOf:
          - $ref: https://opengeospatial.github.io/bblocks/annotated-schemas/geo/json-fg/feature-lenient/schema.yaml
          - oneOf:
            - $ref: '#/$defs/movingFeature'
      coordRefSys:
        $ref: '#/$defs/coordRefSys'
      tempRefSys:
        $ref: '#/$defs/tempRefSys'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTRS
        x-jsonld-type: '@id'
      label:
        $ref: '#/$defs/nullableString'
    $anchor: movingFeatureCollection
  datetimes:
    type: array
    uniqueItems: true
    minItems: 1
    items:
      $ref: '#/$defs/dateTimeValue'
    $anchor: datetimes
  temporalPrimitiveGeometry:
    type: object
    title: TemporalPrimitiveGeometry Object
    required:
    - type
    - datetimes
    - coordinates
    dependentRequired:
      orientations:
      - base
    properties:
      type:
        type: string
        enum:
        - MovingPoint
        - MovingLineString
        - MovingPolygon
        - MovingPointCloud
      datetimes:
        $ref: '#/$defs/datetimes'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/datetimes
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#dateTime
        x-jsonld-container: '@list'
      coordinates:
        oneOf:
        - type: array
          minItems: 2
          items:
            type: array
            minItems: 2
            items:
              type: number
        - type: array
          minItems: 2
          items:
            type: array
            minItems: 2
            items:
              type: array
              minItems: 2
              items:
                type: number
        - type: array
          minItems: 2
          items:
            type: array
            items:
              type: array
              minItems: 4
              items:
                type: array
                minItems: 2
                items:
                  type: number
      interpolation:
        $ref: '#/$defs/geometryInterpolation'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/interpolation
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
      base:
        oneOf:
        - type: 'null'
        - $ref: '#/$defs/linkObject'
      orientations:
        oneOf:
        - type: 'null'
        - type: array
          items:
            $ref: '#/$defs/orientation'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/orientations
        x-jsonld-type: '@id'
      coordRefSys:
        $ref: '#/$defs/coordRefSys'
      tempRefSys:
        $ref: '#/$defs/tempRefSys'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTRS
        x-jsonld-type: '@id'
    additionalProperties: false
    $anchor: temporalPrimitiveGeometry
  geometryInterpolation:
    title: Interpolation method for TemporalPrimitiveGeometry (MotionCurve)
    anyOf:
    - type: string
      enum:
      - Discrete
      - Step
      - Linear
      - Quadratic
      - Cube
      default: Linear
    - type: string
      format: uri
    $anchor: geometryInterpolation
  temporalComplexGeometry:
    type: object
    title: TemporalComplexGeometry Object
    required:
    - type
    - prisms
    properties:
      type:
        type: string
        enum:
        - MovingGeometryCollection
      prisms:
        type: array
        items:
          $ref: '#/$defs/temporalPrimitiveGeometry'
      coordRefSys:
        $ref: '#/$defs/coordRefSys'
      tempRefSys:
        $ref: '#/$defs/tempRefSys'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasTRS
        x-jsonld-type: '@id'
    additionalProperties: false
    $anchor: temporalComplexGeometry
  orientation:
    type: object
    required:
    - scales
    - angles
    properties:
      scales:
        type: array
        minItems: 3
        maxItems: 3
        items:
          type: number
      angles:
        type: array
        minItems: 3
        maxItems: 3
        items:
          type: number
    additionalProperties: false
    $anchor: orientation
  parametricValues:
    type: object
    required:
    - datetimes
    properties:
      datetimes:
        $ref: '#/$defs/datetimes'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/datetimes
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#dateTime
        x-jsonld-container: '@list'
    patternProperties:
      ^S_:
        anyOf:
        - $ref: '#/$defs/measureType'
        - $ref: '#/$defs/textType'
        - $ref: '#/$defs/imageType'
    additionalProperties: false
    $anchor: parametricValues
  measureType:
    type: object
    required:
    - type
    - values
    properties:
      type:
        type: string
        enum:
        - Measure
      values:
        type: array
        items:
          oneOf:
          - type: 'null'
          - type: number
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/values
        x-jsonld-container: '@list'
      interpolation:
        $ref: '#/$defs/propertyInterpolation'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/interpolation
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
      form:
        anyOf:
        - type: string
          minLength: 3
          maxLength: 3
        - type: string
          format: uri
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/form
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
      description:
        type: string
    additionalProperties: false
    $anchor: measureType
  textType:
    type: object
    required:
    - type
    - values
    properties:
      type:
        type: string
        enum:
        - Text
      values:
        type: array
        items:
          oneOf:
          - type: 'null'
          - type: string
          - type: boolean
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/values
        x-jsonld-container: '@list'
      interpolation:
        $ref: '#/$defs/propertyInterpolation'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/interpolation
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
      description:
        type: string
    additionalProperties: false
    $anchor: textType
  imageType:
    type: object
    required:
    - type
    - values
    properties:
      type:
        type: string
        enum:
        - Image
      values:
        type: array
        items:
          oneOf:
          - type: 'null'
          - type: string
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/values
        x-jsonld-container: '@list'
      interpolation:
        $ref: '#/$defs/propertyInterpolation'
        x-jsonld-id: https://w3id.org/ogc/movingfeatures/interpolation
        x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
      description:
        type: string
    additionalProperties: false
    $anchor: imageType
  propertyInterpolation:
    title: Interpolation method for ParametricValues
    anyOf:
    - type: string
      enum:
      - Discrete
      - Step
      - Linear
      - Regression
      default: Discrete
    - type: string
      format: uri
    $anchor: propertyInterpolation
  namedCRS:
    type: object
    required:
    - type
    - properties
    properties:
      type:
        type: string
        enum:
        - Name
      properties:
        type: object
        required:
        - name
        additionalProperties: false
        properties:
          name:
            type: string
            default: urn:ogc:def:coordRefSys:OGC:1.3:CRS84
    additionalProperties: false
    $anchor: namedCRS
  linkedCRS:
    type: object
    required:
    - type
    - properties
    properties:
      type:
        type: string
        enum:
        - Link
      properties:
        $ref: '#/$defs/linkObject'
    additionalProperties: false
    $anchor: linkedCRS
  namedTRS:
    type: object
    required:
    - type
    - properties
    properties:
      type:
        type: string
        enum:
        - Name
      properties:
        type: object
        required:
        - name
        additionalProperties: false
        properties:
          name:
            type: string
            default: urn:ogc:data:time:iso8601
    additionalProperties: false
    $anchor: namedTRS
anyOf:
- $ref: '#/$defs/movingFeatureCollection'
- $ref: '#/$defs/movingFeature'
x-jsonld-extra-terms:
  MovingFeature:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/MovingFeature
    x-jsonld-type: '@id'
  prism:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasFoliation
    x-jsonld-type: '@id'
  foliation:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasFoliation
    x-jsonld-type: '@id'
  leaves:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasLeaf
    x-jsonld-type: '@id'
    x-jsonld-container: '@list'
  leaf:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/hasLeaf
    x-jsonld-type: '@id'
  times:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/times
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#double
    x-jsonld-container: '@list'
  datetimes:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/datetimes
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#dateTime
    x-jsonld-container: '@list'
  interpolation:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/interpolation
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
  atTime:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/atTime
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#dateTime
  validTime:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/validTime
    x-jsonld-type: '@id'
  orientations:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/orientations
    x-jsonld-type: '@id'
  values:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/values
    x-jsonld-container: '@list'
  form:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/form
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#string
  measure:
    x-jsonld-id: https://w3id.org/ogc/movingfeatures/measure
    x-jsonld-type: http://www.w3.org/2001/XMLSchema#double
  MovingPoint: https://w3id.org/ogc/movingfeatures/MovingPoint
  MovingLineString: https://w3id.org/ogc/movingfeatures/MovingLineString
  MovingPolygon: https://w3id.org/ogc/movingfeatures/MovingPolygon
  Prism: https://w3id.org/ogc/movingfeatures/Prism
  TemporalGeometry: https://w3id.org/ogc/movingfeatures/TemporalGeometry
  Foliation: https://w3id.org/ogc/movingfeatures/Foliation
  Leaf: https://w3id.org/ogc/movingfeatures/Leaf
  ParametricValues: https://w3id.org/ogc/movingfeatures/ParametricValues
  Linear: http://www.opengis.net/def/interpolation/Linear
  Step: http://www.opengis.net/def/interpolation/Step
  Discrete: http://www.opengis.net/def/interpolation/Discrete
  Timestamp: http://www.opengis.net/def/param/Timestamp
  Measure: http://www.opengis.net/def/param/Measure
x-jsonld-base: https://w3id.org/ogc/movingfeatures/prism/
x-jsonld-vocab: https://w3id.org/ogc/movingfeatures#
x-jsonld-prefixes:
  mf: https://w3id.org/ogc/movingfeatures/
  xsd: http://www.w3.org/2001/XMLSchema#
  time: http://www.w3.org/2006/time#
  dcterms: http://purl.org/dc/terms/
x-bblocks-metadata:
  itemIdentifier: ogc.geo.moving-features.schema
  register: https://ogcincubator.github.io/bblocks-movingfeatures/build/register.json
  version: '1.0'
  dateOfLastChange: '2026-01-25'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-movingfeatures/build/annotated/geo/moving-features/schema/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-movingfeatures/build/annotated/geo/moving-features/schema/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "@base": "https://w3id.org/ogc/movingfeatures/prism/",
    "@vocab": "https://w3id.org/ogc/movingfeatures#",
    "features": {
      "@context": {
        "features": {
          "@container": "@set",
          "@id": "geojson:features"
        },
        "type": "@type",
        "id": "@id",
        "geometry": "geojson:geometry",
        "links": {
          "@context": {
            "href": {
              "@type": "@id",
              "@id": "oa:hasTarget"
            },
            "rel": {
              "@context": {
                "@base": "http://www.iana.org/assignments/relation/"
              },
              "@id": "http://www.iana.org/assignments/relation",
              "@type": "@id"
            },
            "type": "dcterms:type",
            "hreflang": "dcterms:language",
            "title": "rdfs:label",
            "length": "dcterms:extent"
          },
          "@id": "rdfs:seeAlso"
        },
        "featureType": "@type",
        "time": {
          "@context": {
            "date": {
              "@id": "time:hasTime",
              "@type": "xsd:date"
            },
            "timestamp": {
              "@id": "time:hasTime",
              "@type": "xsd:dateTime"
            },
            "interval": {
              "@id": "time:hasTime",
              "@container": "@list"
            }
          },
          "@id": "dcterms:time"
        },
        "coordRefSys": "http://www.opengis.net/def/glossary/term/CoordinateReferenceSystemCRS",
        "place": "dcterms:spatial",
        "Prism": {
          "@id": "geojson:Prism",
          "@context": {
            "base": "geojson:prismBase",
            "lower": "geojson:prismLower",
            "upper": "geojson:prismUpper"
          }
        }
      }
    },
    "tempRefSys": {
      "@id": "mf:hasTRS",
      "@type": "@id"
    },
    "temporalGeometry": {
      "@id": "mf:hasTemporalGeometry",
      "@type": "@id",
      "@container": "@set"
    },
    "temporalProperties": {
      "@id": "mf:hasTemporalProperty",
      "@type": "@id",
      "@container": "@set"
    },
    "MovingFeature": {
      "@id": "mf:MovingFeature",
      "@type": "@id"
    },
    "prism": {
      "@id": "mf:hasFoliation",
      "@type": "@id"
    },
    "foliation": {
      "@id": "mf:hasFoliation",
      "@type": "@id"
    },
    "leaves": {
      "@id": "mf:hasLeaf",
      "@type": "@id",
      "@container": "@list"
    },
    "leaf": {
      "@id": "mf:hasLeaf",
      "@type": "@id"
    },
    "times": {
      "@id": "mf:times",
      "@type": "xsd:double",
      "@container": "@list"
    },
    "datetimes": {
      "@id": "mf:datetimes",
      "@type": "xsd:dateTime",
      "@container": "@list"
    },
    "interpolation": {
      "@id": "mf:interpolation",
      "@type": "xsd:string"
    },
    "atTime": {
      "@id": "mf:atTime",
      "@type": "xsd:dateTime"
    },
    "validTime": {
      "@id": "mf:validTime",
      "@type": "@id"
    },
    "orientations": {
      "@id": "mf:orientations",
      "@type": "@id"
    },
    "values": {
      "@id": "mf:values",
      "@container": "@list"
    },
    "form": {
      "@id": "mf:form",
      "@type": "xsd:string"
    },
    "measure": {
      "@id": "mf:measure",
      "@type": "xsd:double"
    },
    "MovingPoint": "mf:MovingPoint",
    "MovingLineString": "mf:MovingLineString",
    "MovingPolygon": "mf:MovingPolygon",
    "Prism": "mf:Prism",
    "TemporalGeometry": "mf:TemporalGeometry",
    "Foliation": "mf:Foliation",
    "Leaf": "mf:Leaf",
    "ParametricValues": "mf:ParametricValues",
    "Linear": "http://www.opengis.net/def/interpolation/Linear",
    "Step": "http://www.opengis.net/def/interpolation/Step",
    "Discrete": "http://www.opengis.net/def/interpolation/Discrete",
    "Timestamp": "http://www.opengis.net/def/param/Timestamp",
    "Measure": "http://www.opengis.net/def/param/Measure",
    "Feature": "geojson:Feature",
    "FeatureCollection": "geojson:FeatureCollection",
    "GeometryCollection": "geojson:GeometryCollection",
    "LineString": "geojson:LineString",
    "MultiLineString": "geojson:MultiLineString",
    "MultiPoint": "geojson:MultiPoint",
    "MultiPolygon": "geojson:MultiPolygon",
    "Point": "geojson:Point",
    "Polygon": "geojson:Polygon",
    "properties": "@nest",
    "Polyhedron": "geojson:Polyhedron",
    "MultiPolyhedron": "geojson:MultiPolyhedron",
    "MultiPrism": {
      "@id": "geojson:MultiPrism",
      "@context": {
        "prisms": "geojson:prisms"
      }
    },
    "bbox": {
      "@container": "@list",
      "@id": "geojson:bbox"
    },
    "coordinates": {
      "@container": "@list",
      "@id": "geojson:coordinates"
    },
    "geometries": {
      "@id": "geojson:geometry",
      "@container": "@list"
    },
    "mf": "https://w3id.org/ogc/movingfeatures/",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "time": "http://www.w3.org/2006/time#",
    "dcterms": "http://purl.org/dc/terms/",
    "geojson": "https://purl.org/geojson/vocab#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "oa": "http://www.w3.org/ns/oa#",
    "dct": "http://purl.org/dc/terms/",
    "owlTime": "http://www.w3.org/2006/time#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://ogcincubator.github.io/bblocks-movingfeatures/build/annotated/geo/moving-features/schema/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-movingfeatures](https://github.com/ogcincubator/bblocks-movingfeatures)
* Path: `_sources/schema`

