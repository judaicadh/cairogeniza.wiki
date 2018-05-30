The purpose of this snippet is to get the image links for each subject. To do so, we must separate the URLs into separate columns. 

Instructions for Open Refine: 

* Upload the spreadsheet for the Cairo Geniza Subjects to Open Refine
* On the Left-hand side of the page click the tab for "undo/redo" next to "facet/filter." 
* Once selected, should see an "extract..." and an "apply..." appear below. 
* Click apply.
* Copy the snippet below and paste it into the box labeled "Apply Operation History."
* Click "Perform Operations" found at the bottom of that box in order to apply the command. 
* You should see two columns appear, URL 1 and URL 2, URLs in each cell.

***
`[
  {
    "op": "core/column-split",
    "description": "Split column locations by separator",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "locations",
    "guessCellType": true,
    "removeOriginalColumn": true,
    "mode": "separator",
    "separator": "{\"0\":\"",
    "regex": false,
    "maxColumns": 0
  },
  {
    "op": "core/column-split",
    "description": "Split column locations 2 by separator",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "locations 2",
    "guessCellType": true,
    "removeOriginalColumn": true,
    "mode": "separator",
    "separator": "\",\"1\":\"",
    "regex": false,
    "maxColumns": 0
  },
  {
    "op": "core/column-split",
    "description": "Split column locations 2 2 by separator",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "locations 2 2",
    "guessCellType": true,
    "removeOriginalColumn": true,
    "mode": "separator",
    "separator": "\"}",
    "regex": false,
    "maxColumns": 0
  },
  {
    "op": "core/column-removal",
    "description": "Remove column locations 1",
    "columnName": "locations 1"
  },
  {
    "op": "core/column-removal",
    "description": "Remove column locations 2 2 2",
    "columnName": "locations 2 2 2"
  },
  {
    "op": "core/column-rename",
    "description": "Rename column locations 2 2 1 to URL 2",
    "oldColumnName": "locations 2 2 1",
    "newColumnName": "URL 2"
  },
  {
    "op": "core/column-rename",
    "description": "Rename column locations 2 1 to URL 1",
    "oldColumnName": "locations 2 1",
    "newColumnName": "URL 1"
  }
]`