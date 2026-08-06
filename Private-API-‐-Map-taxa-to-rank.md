**Description**  
This endpoint maps taxa to their corresponding taxon at a specified taxonomic rank (e.g. mapping a species-level taxon to its genus). It accepts a list of taxon ID lists (typically one list per peptide) and, for each input list, returns the distinct taxa found at the requested rank. Taxa that have no ancestor (or descendant) at the requested rank are omitted from the result.

**Endpoint URL**  
`/private_api/taxa2rank`  

**Request Method**  
`POST`  

**Request Parameters**  

| Parameter | Type     | Required | Description                                                        | Example Value            |
|-----------|----------|----------|----------------------------------------------------------------------|---------------------------|
| taxa      | `array`  | Yes      | A list of taxon ID lists to map, one list per peptide                | `[[1638, 2], [1639]]`     |
| rank      | `string` | Yes      | The taxonomic rank to map the taxa to. See below for allowed values  | `"genus"`                 |

**Response**  
The response is a JSON object with the following field:  

| Field       | Type            | Description                                                                                     |
|-------------|-----------------|---------------------------------------------------------------------------------------------------|
| mapped_taxa | `array[array]`  | For each input list of taxa, the distinct taxon IDs found at the requested rank                   |

Example Response:  
```json
{
  "mapped_taxa": [
    [9605],
    [9604]
  ]
}
```

## Example

**Request:**

```bash
curl -X POST https://unipept.ugent.be/private_api/taxa2rank \
-H "Content-Type: application/json" \
-d '{
  "taxa": [[9606], [9598, 9601]],
  "rank": "genus"
}'
```

**Response:**

```json
{
  "mapped_taxa": [
    [9605],
    [9604, 9605]
  ]
}
```

**Notes**  
- The `rank` parameter is matched case-insensitively (e.g. `"Genus"` and `"genus"` are equivalent).
- If `rank` is not a recognized taxonomic rank, the API responds with a `400 Bad Request` error.
- Within each inner list, the resulting taxa are deduplicated — if multiple input taxa map to the same taxon at the requested rank, it is only included once.
- Taxa without a defined ancestor/descendant at the requested rank are silently omitted from the corresponding result list.
- Lookups are cached per request, so duplicate taxon IDs across the input are only resolved once.
