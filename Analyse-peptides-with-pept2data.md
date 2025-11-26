**Description**  
This endpoint processes a list of peptides, providing functional annotations (FA), taxonomic lineage information, and other relevant data for each peptide.

**Endpoint URL**  
`/mpa/pept2data`  

**Request Method**  
`POST`  

**Request Parameters**

| Parameter        | Type               | Required | Description                                                                                                                                                                                                                                                                                   | Example Value |
|------------------|--------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| `peptides`       | `array of strings` | No       | List of peptide sequences to analyze.                                                                                                                                                                                                                                                         | `N/A`         |
| `equate_il`      | `boolean`          | Yes      | Whether to treat isoleucine and leucine as identical.                                                                                                                                                                                                                                         | `true`        |
| `tryptic`        | `boolean`          | Yes      | Whether to use tryptic peptides (i.e., peptides that are tryptic or semi-tryptic).                                                                                                                                                                                                            | `true`        |
| `cutoff`         | `integer`          | Yes      | Amount of proteins that should be analysed for the aggregation of functional annotations and computation of LCA. Setting this to a higher value will significantly degrade performance of the API. If more associations than cutoff are encountered, `lca` will always be reported as `root`. | `10000`       |
| `report_taxa`    | `boolean`          | Yes      | Whether to report taxa information. If true, a new array (with the key `taxa`) will be added to the output JSON object. | `false`       |                                                                                                                                                               
| `blacklist_crap` | `boolean`          | No       | Whether to filter out peptides that share a protein that's included in the cRAP protein list | `false`       |
| `validate_taxa`  | `boolean`          | No       | Whether to only look at valid taxa (defined by the Unipept filter) when calculating the LCA | `true` |
| `filter`         | `object`           | Yes      | Optional filters for the results. Can be `taxa`, `proteomes`, or `proteins`.                                                                                                                                                                                                             | `N/A`         |


**Filter Options**

| Filter Type | Description                                                                                                                                                                                | Example Value                    |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| `taxa`      | Filter by taxonomic IDs (set of integers). All children of these taxa in the NCBI taxonomy will also be considered. If the taxon ID `1` (= root) is present, no filtering will be applied. | `[2, 10090, 224308]`             |
| `proteomes` | Filter by proteome identifiers (set of strings). Must be a list of UniProt reference proteome IDs.                                                                                         | `{"UP000000625", "UP000000589"}` |
| `proteins`  | Filter by protein identifiers (set of strings). Must be a list of UniProt Accession IDs.                                                                                                   | `{"A0A0C5B5G6","A0JNW5"}`        |

**Response**  
The response is a JSON array where each element contains the following fields:

| Field      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     | Example Value                                                                                                                                                         |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sequence` | The peptide sequence provided in the input list.                                                                                                                                                                                                                                                                                                                                                                                                | `"AKLADSVVYLSEGLPALQLGQEFLR"`                                                                                                                                         |
| `lca`      | The Lowest Common Ancestor (LCA) taxon ID for the filtered proteins associated with the peptide.                                                                                                                                                                                                                                                                                                                                                | `1678`                                                                                                                                                                |
| `lineage`  | A list representing the lineage of the LCA taxon. The list includes parent taxa and nulls for missing ancestors.                                                                                                                                                                                                                                                                                                                                | `[2, null, null, null, 201174, null, null, 1760, null, null, 85004, null, null, null, 31953, null, null, null, 1678, null, null, null, null, null, null, null, null]` |
| `fa`       | Functional aggregation data that includes counts of associated functional terms such as Gene Ontology (GO), InterPro (IPR), and Enzyme Commission (EC) terms. The counts denote how many of the proteins matching the provided peptide sequence are annotated with at least one of each specific type of functional annotation. For example, `"GO": 26` means that 26 proteins associated with this peptide are linked to one or more GO terms. | `{"counts": {"all": 26, "GO": 26, "IPR": 26, "EC": 26}, "data": {"GO:0051060": 22, "GO:0016020": 22, "EC:3.2.1.1": 26, "IPR:IPR004193": 26}}`                         |
| `taxa`     | A list of taxon IDs associated with the filtered proteins, if `report_taxa` is true.                                                                                                                                                                                                                                                                                                                                                            | `[2, 10090, 224308]`                                                                                                                                                  |


## Example

**Request:**

```json
{
  "peptides": ["AQAALVNDLAER", "LNMLMQSAFFK", "AKLADSVVYLSEGLPALQLGQEFLR", "LADSVVYLSEGLPALQLGQEFLR", "TPTALVLTR", "RKLPFTAGANGEQKDSDTEK", "LKELLSEGADVNVK", "LAAAQAALAEK", "LFLAGK", "NLLYTRSEK", "EPLLSGWLFFR", "YEFGLFNQK", "EKLFQLKALPKKK", "WEQFYVMPLPR"],
  "equate_il": true
}
```

**Response:** 

```json
[
  {
      "sequence": "AKLADSVVYLSEGLPALQLGQEFLR",
      "lca": 1678,
      "lineage": [
          2,
          null,
          null,
          null,
          201174,
          null,
          null,
          1760,
          null,
          null,
          85004,
          null,
          null,
          null,
          31953,
          null,
          null,
          null,
          1678,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null
      ],
      "fa": {
          "counts": {
              "all": 26,
              "GO": 26,
              "IPR": 26,
              "EC": 26
          },
          "data": {
              "GO:0051060": 22,
              "GO:0016020": 22,
              "EC:3.2.1.1": 26,
              "IPR:IPR004193": 26,
              "IPR:IPR013780": 26,
              "IPR:IPR017853": 26,
              "IPR:IPR011840": 26,
              "IPR:IPR014755": 20,
              "IPR:IPR032812": 20,
              "GO:2001070": 24,
              "GO:0046872": 24,
              "GO:0005975": 24,
              "IPR:IPR013783": 26,
              "IPR:IPR014756": 26,
              "IPR:IPR032179": 26,
              "GO:0016798": 2,
              "EC:3.2.1.41": 26,
              "GO:0004556": 24,
              "IPR:IPR013784": 26,
              "IPR:IPR006047": 26,
              "IPR:IPR006046": 26,
              "IPR:IPR005323": 26,
              "IPR:IPR006048": 26,
              "IPR:IPR005085": 26,
              "IPR:IPR031319": 26
          }
      }
  },
  {
      "sequence": "AQAALVNDLAER",
      "lca": 74712,
      "lineage": [
          2,
          null,
          null,
          null,
          201174,
          null,
          null,
          1760,
          null,
          null,
          85013,
          null,
          null,
          null,
          74712,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null,
          null
      ],
      "fa": {
          "counts": {
              "IPR": 28,
              "EC": 28,
              "all": 28,
              "GO": 28
          },
          "data": {
              "IPR:IPR007083": 28,
              "GO:0003899": 28,
              "IPR:IPR007080": 28,
              "GO:0000287": 28,
              "IPR:IPR042102": 28,
              "IPR:IPR007066": 28,
              "EC:2.7.7.6": 28,
              "GO:0006351": 28,
              "IPR:IPR000722": 28,
              "IPR:IPR012754": 28,
              "IPR:IPR006592": 28,
              "IPR:IPR044893": 28,
              "GO:0003677": 28,
              "IPR:IPR038120": 28,
              "IPR:IPR045867": 28,
              "GO:0008270": 28,
              "IPR:IPR007081": 28,
              "GO:0000428": 28
          }
      }
  }
]
```
