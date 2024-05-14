The Flowsheet scripting language uses a sandboxed version of lua.

It includes the following constants, functions and types.

# Constants

## Node Types

| Name  | Value |
| ----- | ----- |
| `NODE_TYPE_BOOL`       | 0 |
| `NODE_TYPE_INT`        | 1 |
| `NODE_TYPE_DECIMAL`    | 2 |
| `NODE_TYPE_PERCENTAGE` | 3 |
| `NODE_TYPE_TEXT`       | 4 |
| `NODE_TYPE_DATETIME`   | 5 |
| `NODE_TYPE_BUTTON`     | 6 |

# Types

## Array
## String
## Number
## Node
## Link

# Sheet Functions

### <code>void clear_sheet ( )</code>

Clears the sheet of all nodes and links.

### <code>void import_sheet ( [String](Scripting#String) filepath )</code>

Includes the flowsheet specified by the filepath into the current sheet.

### <code>void resize_sheet_edge ( [Number](Scripting#Number) edge, [Number](Scripting#Number) offset )</code>

Increases or reduces the size of the sheet from one particular edge. Edge values are 0 for top, 1 for left, 2 for right, 3 for bottom. Positive offset is increasing the size, negative is decreasing the size.

### <code>void select ( [Node | Link] item)</code>

Selects the item in the canvas, showing its properties and highlighting it.

### <code>[Array](Scripting#Array)\[[Node](Scripting#Node)\] get_all_nodes ( )</code>
### <code>[Array](Scripting#Array)\[[Link](Scripting#Link)\] get_all_links ( )</code>

## Node Functions

### <code>[Node](Scripting#Node) get_node ( [Number](Scripting#Number) id )</code>
### <code>[Node](Scripting#Node) add_node ( Vec2 position )</code>
### <code>void remove_node ( [Node](Scripting#Node) node )</code>
### <code>[Node](Scripting#Node) duplicate_node ( [Node](Scripting#Node) node )</code>
### <code>void set_node_type ( [Node](Scripting#Node) node, [Number](Scripting#Number) new_type )</code>

See [[Scripting#node-types]] for the constants you can use.

### <code>void set_node_editable ( [Node](Scripting#Node) node, Boolean editable )</code>
### <code>void set_node_initial_value ( [Node](Scripting#Node) node, Any value )</code>
### <code>void set_node_style ( [Node](Scripting#Node) node, [String](Scripting#String) property_name, Any value)</code>
### <code>void move_node_to ( [Node](Scripting#Node) node, Vec2 new_position )</code>
### <code>void move_node_by ( [Node](Scripting#Node) node, Vec2 offset )</code>

## Link Functions

### <code>[Link](Scripting#Link) get_link ( [Number](Scripting#Number) source_node_id, [Number](Scripting#Number) target_node_id )</code>
### <code>[Link](Scripting#Link) add_link ( [Node](Scripting#Node) source_node, [Node](Scripting#Node) target_node )</code>
### <code>void remove_link ( [Link](Scripting#Link) link )</code>
### <code>void set_link_formula ( [Link](Scripting#Link) link, [String](Scripting#String) formula )</code>
### <code>void set_link_style ( [Link](Scripting#Link) link, [String](Scripting#String) property_name, Any value )</code>

## Style Functions

### <code>void set_sheet_style ( [String](Scripting#String) property_name, Any value )</code>
### <code>void set_default_node_style ( [String](Scripting#String) property_name, Any value )</code>
### <code>void set_default_link_style ( [String](Scripting#String) property_name, Any value )</code>

## Script Functions

### <code>void set_sheet_script ( [String](Scripting#String) code )</code>
### <code>void set_node_script ( [Node](Scripting#Node) node, [String](Scripting#String) code )</code>
