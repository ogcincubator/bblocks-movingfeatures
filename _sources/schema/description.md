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