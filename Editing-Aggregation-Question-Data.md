**Information:**

Applying the command below into Open Refine will give you a spreadsheet that splits columns by script type, (whether Arabic, Hebrew, or Both), by script style based on script type (Formal Hebrew, Informal Hebrew, Hebrew Formal and Informal, Formal Arabic, Informal Arabic, Arabic Formal and Informal, Both Hebrew and Arabic Formal, or Both Hebrew and Arabic Informal), and by whether users have marked that the fragment is too hard, does not contain text or is illegible. In addition, columns were also added from an external subject spreadsheet, which contains urls for each subject image. 

**Please note:**

* By applying the command below, the spreadsheet will be adapted from the one you receive from Zooniverse's aggregation command (see the aggregation tutorial). 
* The last two columns (data.formal and data.informal) were kept solely for reference, but are not helpful as the data has been broken down into components of script type and then script style. 
* You need to have a subject spreadsheet already created in open refine named Subjects in order for this to work properly.

`[
  {
    "op": "core/row-reorder",
    "description": "Reorder rows",
    "mode": "record-based",
    "sorting": {
      "criteria": [
        {
          "errorPosition": 1,
          "caseSensitive": false,
          "valueType": "string",
          "column": "subject_id",
          "blankPosition": 2,
          "reverse": false
        }
      ]
    }
  },
  {
    "op": "core/column-addition",
    "description": "Create column subject_id1 at index 1 based on column subject_id using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "subject_id1",
    "columnInsertIndex": 1,
    "baseColumnName": "subject_id",
    "expression": "grel:value",
    "onError": "keep-original"
  },
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column subject_id",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "subject_id"
  },
  {
    "op": "core/blank-down",
    "description": "Blank down cells in column subject_id",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "subject_id"
  },
  {
    "op": "core/column-addition",
    "description": "Create column URL 1 at index 1 based on column subject_id using expression grel:forEach(cross(cell,\"Subjects\",\"subject_id\"),v,v.cells[\"URL 1\"].value)[0]",
    "engineConfig": {
      "mode": "record-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [],
          "selectError": false,
          "invert": false,
          "name": "data.hebrew",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.hebrew"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [],
          "selectError": false,
          "invert": false,
          "name": "data.arabic",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.arabic"
        }
      ]
    },
    "newColumnName": "URL 1",
    "columnInsertIndex": 1,
    "baseColumnName": "subject_id",
    "expression": "grel:forEach(cross(cell,\"Subjects\",\"subject_id\"),v,v.cells[\"URL 1\"].value)[0]",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column URL 2 at index 2 based on column subject_id using expression grel:forEach(cross(cell,\"Subjects\",\"subject_id\"),v,v.cells[\"URL 2\"].value)[0]",
    "engineConfig": {
      "mode": "record-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [],
          "selectError": false,
          "invert": false,
          "name": "data.hebrew",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.hebrew"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [],
          "selectError": false,
          "invert": false,
          "name": "data.arabic",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.arabic"
        }
      ]
    },
    "newColumnName": "URL 2",
    "columnInsertIndex": 2,
    "baseColumnName": "subject_id",
    "expression": "grel:forEach(cross(cell,\"Subjects\",\"subject_id\"),v,v.cells[\"URL 2\"].value)[0]",
    "onError": "set-to-blank"
  },
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column URL 1",
    "engineConfig": {
      "mode": "record-based",
      "facets": []
    },
    "columnName": "URL 1"
  },
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column URL 2",
    "engineConfig": {
      "mode": "record-based",
      "facets": []
    },
    "columnName": "URL 2"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Hebrew Formal at index 11 based on column data.formal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T3",
                "l": "T3"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.formal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.formal"
        }
      ]
    },
    "newColumnName": "Hebrew Formal",
    "columnInsertIndex": 11,
    "baseColumnName": "data.formal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Hebrew Informal at index 14 based on column data.informal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T3",
                "l": "T3"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.informal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.informal"
        }
      ]
    },
    "newColumnName": "Hebrew Informal",
    "columnInsertIndex": 14,
    "baseColumnName": "data.informal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Arabic Informal at index 14 based on column data.informal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T2",
                "l": "T2"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.informal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.informal"
        }
      ]
    },
    "newColumnName": "Arabic Informal",
    "columnInsertIndex": 14,
    "baseColumnName": "data.informal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Arabic Formal at index 11 based on column data.formal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T2",
                "l": "T2"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.formal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.formal"
        }
      ]
    },
    "newColumnName": "Arabic Formal",
    "columnInsertIndex": 11,
    "baseColumnName": "data.formal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Arabic Formal and Informal at index 10 based on column data.both using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T2",
                "l": "T2"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.both",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.both"
        }
      ]
    },
    "newColumnName": "Arabic Formal and Informal",
    "columnInsertIndex": 10,
    "baseColumnName": "data.both",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Hebrew Formal and Informal at index 10 based on column data.both using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T3",
                "l": "T3"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.both",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.both"
        }
      ]
    },
    "newColumnName": "Hebrew Formal and Informal",
    "columnInsertIndex": 10,
    "baseColumnName": "data.both",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Both Formal at index 13 based on column data.formal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T1",
                "l": "T1"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.formal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.formal"
        }
      ]
    },
    "newColumnName": "Both Formal",
    "columnInsertIndex": 13,
    "baseColumnName": "data.formal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Both Informal at index 18 based on column data.informal using expression grel:value",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": "T1",
                "l": "T1"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "task",
          "omitBlank": false,
          "type": "list",
          "columnName": "task"
        },
        {
          "omitError": false,
          "expression": "value",
          "selectBlank": true,
          "selection": [],
          "selectError": false,
          "invert": true,
          "name": "data.informal",
          "omitBlank": false,
          "type": "list",
          "columnName": "data.informal"
        }
      ]
    },
    "newColumnName": "Both Informal",
    "columnInsertIndex": 18,
    "baseColumnName": "data.informal",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-reorder",
    "description": "Reorder columns",
    "columnNames": [
      "subject_id",
      "URL 1",
      "URL 2",
      "subject_id1",
      "workflow_id",
      "task",
      "reducer",
      "data.None",
      "Hebrew Formal",
      "Hebrew Informal",
      "Hebrew Formal and Informal",
      "Arabic Formal",
      "Arabic Informal",
      "Arabic Formal and Informal",
      "Both Formal",
      "Both Informal",
      "data.the-text-on-the-fragment-is-illegible",
      "data.there-is-no-text-on-either-side-of-this-fragment",
      "data.this-one-looks-too-hard-show-me-another-image",
      "data.arabic",
      "data.formal",
      "data.both",
      "data.informal",
      "data.hebrew"
    ]
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Hebrew Formal",
    "columnName": "Hebrew Formal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Hebrew Informal",
    "columnName": "Hebrew Informal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Hebrew Formal and Informal",
    "columnName": "Hebrew Formal and Informal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Arabic Formal",
    "columnName": "Arabic Formal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Arabic Informal",
    "columnName": "Arabic Informal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Arabic Formal and Informal",
    "columnName": "Arabic Formal and Informal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Both Formal",
    "columnName": "Both Formal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/multivalued-cell-join",
    "description": "Join multi-valued cells in column Both Informal",
    "columnName": "Both Informal",
    "keyColumnName": "subject_id",
    "separator": ""
  },
  {
    "op": "core/column-reorder",
    "description": "Reorder columns",
    "columnNames": [
      "subject_id",
      "URL 1",
      "URL 2",
      "subject_id1",
      "workflow_id",
      "task",
      "reducer",
      "data.hebrew",
      "Hebrew Formal",
      "Hebrew Informal",
      "Hebrew Formal and Informal",
      "data.arabic",
      "Arabic Formal",
      "Arabic Informal",
      "Arabic Formal and Informal",
      "data.both",
      "Both Formal",
      "Both Informal",
      "data.None",
      "data.the-text-on-the-fragment-is-illegible",
      "data.there-is-no-text-on-either-side-of-this-fragment",
      "data.this-one-looks-too-hard-show-me-another-image",
      "data.formal",
      "data.informal"
    ]
  }
]
`

