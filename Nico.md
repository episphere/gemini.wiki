## Nico's Cervical cancer Pathology reports
Notes on data structure with the help of Gemini 2.5 PRO

### Data
```javascript
dt = await (await fetch('https://raw.githubusercontent.com/episphere/gemini/main/doc/Electronic path data exa mple(Sheet1)2_5_pro.json')).json()
```
Proposed data structure for the 75 reports provided:

```JSON
{
    "report_id": "...",
    "clinical_history": "...",
    "personnel": [],
    "specimens": [
      {
        "specimen_id": "...",
        "source_procedure": "...",
        "diagnosis": [],
        "gross_description": "...",
        "microscopic_description": "...",
        "comments": []
      }
    ],
    "disclaimer": "...",
    "certification_statement": "..."
  }
```
### short schema metadata

```JSON
{
  "Chronic cervicitis": {"enum": ["yes","no"]},
  "HPV 18": {"enum": ["yes","no"]},
  "Transformation Zone/Endocervical Glands": {"enum": ["Present","Absent"]}
}
```
generated schema
```javascript
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "Chronic cervicitis": {
      "type": "object",
      "properties": {
        "enum": {
          "type": "array",
          "items": [
            {
              "type": "string"
            },
            {
              "type": "string"
            }
          ]
        }
      },
      "required": [
        "enum"
      ]
    },
    "HPV 18": {
      "type": "object",
      "properties": {
        "enum": {
          "type": "array",
          "items": [
            {
              "type": "string"
            },
            {
              "type": "string"
            }
          ]
        }
      },
      "required": [
        "enum"
      ]
    },
    "Transformation Zone/Endocervical Glands": {
      "type": "object",
      "properties": {
        "enum": {
          "type": "array",
          "items": [
            {
              "type": "string"
            },
            {
              "type": "string"
            }
          ]
        }
      },
      "required": [
        "enum"
      ]
    }
  },
  "required": [
    "Chronic cervicitis",
    "HPV 18",
    "Transformation Zone/Endocervical Glands"
  ]
}
```

## Wrangling 

### text to indexed rows

```javascript
txt = await(await fetch('https://raw.githubusercontent.com/episphere/gemini/main/doc/Electronic%20path%20data%20example(Sheet1).csv')).text()
rows=txt.split(/\r\n/).slice(0,-1) // blank tail removed
rows=rows.map(function(row){return {txt:row,report_id:row.match(/[\w]+/)[0]}})
```
### list possible diagnostics

```javascript
dt = await (await fetch('https://raw.githubusercontent.com/episphere/gemini/main/doc/Electronic path data exa mple(Sheet1)2_5_pro.json')).json();
diagnostics=[]
specimens=[]
dt.forEach(function(d,i){
    try{
        d.specimens.forEach((sp,j)=>{
            sp.diagnosis.forEach((dia,k)=>{
                diagnostics.push(dia)
            })
        })
    }
    catch(err){
        console.log(err)
    }
})
diagnostics=[...new Set(diagnostics)]
```
