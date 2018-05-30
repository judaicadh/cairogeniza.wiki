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
  }
]`