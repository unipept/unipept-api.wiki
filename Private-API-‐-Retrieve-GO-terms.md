**Description**  
This endpoint retrieves descriptive information for a list of Gene Ontology (GO) terms. Each GO term is mapped to its name and namespace, which describe the biological process, molecular function, or cellular component associated with the term.  

**Endpoint URL**  
`/private_api/goterms`  

**Request Method**  
`POST`  

**Request Parameters**  

| Parameter | Type    | Required | Description                 | Example Value                  |
|-----------|---------|----------|-----------------------------|--------------------------------|
| goterms   | `array` | Yes      | List of GO term identifiers | `["GO:0015297", "GO:0016780"]` |

**Response**  
The response is a JSON array where each element contains the following fields:  

| Field     | Type   | Description                                                                            |
|-----------|--------|----------------------------------------------------------------------------------------|
| code      | string | The GO term identifier                                                                 |
| name      | string | The descriptive name of the GO term                                                    |
| namespace | string | The GO namespace (`molecular function`, `biological process`, or `cellular component`) |

Example Response:  
```json
[
  {
    "code": "GO:0015297",
    "name": "antiporter activity",
    "namespace": "molecular function"
  },
  {
    "code": "GO:0015942",
    "name": "formate metabolic process",
    "namespace": "biological process"
  }
]
```

## Example

**Request:**

```bash
curl -X POST https://unipept.ugent.be/private_api/goterms \
-H "Content-Type: application/json" \
-d '{
  "goterms": ["GO:0015297", "GO:0016780", "GO:0015942"]
}'
```

**Response**

```json
[
  {
    "code": "GO:0015297",
    "name": "antiporter activity",
    "namespace": "molecular function"
  },
  {
    "code": "GO:0016780",
    "name": "phosphotransferase activity, for other substituted phosphate groups",
    "namespace": "molecular function"
  },
  {
    "code": "GO:0015942",
    "name": "formate metabolic process",
    "namespace": "biological process"
  }
]
```