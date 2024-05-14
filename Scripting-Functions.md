# Constants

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

# Sheet Functions

### <code>void clear_sheet ( )</code>

Clears the sheet of all nodes and links.

### <code>void import_sheet ( [String](Scripting-Types#String) filepath )</code>

Includes the flowsheet specified by the filepath into the current sheet.

### <code>void resize_sheet_edge ( [Int](Scripting-Types#Int) edge, [Float](Scripting-Types#Float) offset )</code>

Increases or reduces the size of the sheet from one particular edge. Edge values are 0 for top, 1 for left, 2 for right, 3 for bottom. Positive offset is increasing the size, negative is decreasing the size.

### <code>void select ( [Node | Link] item)</code>

Selects the item in the canvas, showing its properties and highlighting it.

### <code>[Array](Scripting-Types#Array)\[[Node](Scripting-Types#Node)\] get_all_nodes ( )</code>
### <code>[Array](Scripting-Types#Array)\[[Link](Scripting-Types#Link)\] get_all_links ( )</code>

# Node Functions

### <code>[Node](Scripting-Types#Node) get_node ( [Int](Scripting-Types#Int) id )</code>
### <code>[Node](Scripting-Types#Node) add_node ( Vec2 position )</code>
### <code>void remove_node ( [Node](Scripting-Types#Node) node )</code>
### <code>[Node](Scripting-Types#Node) duplicate_node ( [Node](Scripting-Types#Node) node )</code>
### <code>void set_node_type ( [Node](Scripting-Types#Node) node, [Int](Scripting-Types#Int) new_type )</code>

See [[Scripting-Types#node-types]] for the constants you can use.

### <code>void set_node_editable ( [Node](Scripting-Types#Node) node, Boolean editable )</code>
### <code>void set_node_initial_value ( [Node](Scripting-Types#Node) node, Any value )</code>
### <code>void set_node_style ( [Node](Scripting-Types#Node) node, [String](Scripting-Types#String) property_name, Any value)</code>
### <code>void move_node_to ( [Node](Scripting-Types#Node) node, Vec2 new_position )</code>
### <code>void move_node_by ( [Node](Scripting-Types#Node) node, Vec2 offset )</code>

# Link Functions

### <code>[Link](Scripting-Types#Link) get_link ( [Int](Scripting-Types#Int) source_node_id, [Int](Scripting-Types#Int) target_node_id )</code>
### <code>[Link](Scripting-Types#Link) add_link ( [Node](Scripting-Types#Node) source_node, [Node](Scripting-Types#Node) target_node )</code>
### <code>void remove_link ( [Link](Scripting-Types#Link) link )</code>
### <code>void set_link_formula ( [Link](Scripting-Types#Link) link, [String](Scripting-Types#String) formula )</code>
### <code>void set_link_style ( [Link](Scripting-Types#Link) link, [String](Scripting-Types#String) property_name, Any value )</code>

# Style Functions

### <code>void set_sheet_style ( [String](Scripting-Types#String) property_name, Any value )</code>
### <code>void set_default_node_style ( [String](Scripting-Types#String) property_name, Any value )</code>
### <code>void set_default_link_style ( [String](Scripting-Types#String) property_name, Any value )</code>

# Script Functions

### <code>void set_sheet_script ( [String](Scripting-Types#String) code )</code>
### <code>void set_node_script ( [Node](Scripting-Types#Node) node, [String](Scripting-Types#String) code )</code>
