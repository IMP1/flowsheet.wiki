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

### `void clear_sheet ( )`

Clears the sheet of all nodes and links.

### `void import_sheet ( String filepath )`

Includes the flowsheet specified by the filepath into the current sheet.

### `void resize_sheet_edge ( Number edge, Number offset )`

Increases or reduces the size of the sheet from one particular edge. Edge values are 0 for top, 1 for left, 2 for right, 3 for bottom. Positive offset is increasing the size, negative is decreasing the size.

### `void select ( [Node | Link] item)`

Selects the item in the canvas, showing its properties and highlighting it.

### `Array[Node] get_all_nodes ( )`
### `Array[Link] get_all_links ( )`

## Node Functions

### `Node get_node ( Number id )`
### `Node add_node ( Vec2 position )`
### `void remove_node ( Node node )`
### `Node duplicate_node ( Node node )`
### `void set_node_type ( Node node, Number new_type )`

See [[Scripting#node-types]] for the constants you can use.

### `void set_node_editable ( Node node, Boolean editable )`
### `void set_node_initial_value ( Node node, Any value )`
### `void set_node_style ( Node node, String property_name, Any value)`
### `void move_node_to ( Node node, Vec2 new_position )`
### `void move_node_by ( Node node, Vec2 offset )`

## Link Functions

### `Link get_link ( Number source_node_id, Number target_node_id )`
### `Link add_link ( Node source_node, Node target_node )`
### `void remove_link ( Link link )`
### `void set_link_formula ( Link link, String formula )`
### `void set_link_style ( Link link, String property_name, Any value )`

## Style Functions

### `void set_sheet_style ( String property_name, Any value )`
### `void set_default_node_style ( String property_name, Any value )`
### `void set_default_link_style ( String property_name, Any value )`

## Script Functions

### `void set_sheet_script ( String code )`
### `void set_node_script ( Node node, String code )`
