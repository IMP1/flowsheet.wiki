# Scripting API

The Flowsheet scripting language uses a sandboxed version of lua.

It includes the following constants, functions and types.

## Constants

### Node Types

| Name  | Value |
| ----- | ----- |
| `NODE_TYPE_BOOL`       | 0 |
| `NODE_TYPE_INT`        | 1 |
| `NODE_TYPE_DECIMAL`    | 2 |
| `NODE_TYPE_PERCENTAGE` | 3 |
| `NODE_TYPE_TEXT`       | 4 |
| `NODE_TYPE_DATETIME`   | 5 |
| `NODE_TYPE_BUTTON`     | 6 |

## Types




## Sheet Functions

### clear_sheet

Arguments: None

Return Type: None

Clears the sheet of all nodes and links.

### import_sheet

Arguments: file_path (String)

Return Type: None

Includes the flowsheet specified by the filepath into the current sheet.

### resize_sheet_edge

Arguments: edge (Number), offset (Number)

Return Type: None

Increases or reduces the size of the sheet from one particular edge. Edge values are 0 for top, 1 for left, 2 for right, 3 for bottom. Positive offset is increasing the size, negative is decreasing the size.

### select

Arguments: item (Node | Link)

Return Type: None

Selects the item in the canvas, showing its properties and highlighting it.

### get_all_nodes

Arguments: None

Return Type: Array[Node]

### get_all_links

Arguments: None

Return Type: Array[Link]

## Node Functions

### add_node
### remove_node
### duplicate_node
### set_node_type
### set_node_editable
### set_node_initial_value
### set_node_style
### get_node
### move_node_to
### move_node_by

## Link Functions

### add_link
### remove_link
### set_link_formula
### set_link_style
### get_link

## Style Functions

### set_sheet_style
### set_default_node_style
### set_default_link_style

## Script Functions

### set_sheet_script
### set_node_script
