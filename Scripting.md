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




## Functions

`add_link`

`add_node(position: Vector2) -> Node`

`clear_sheet`

`remove_link`

`remove_node(node: Node)`

`select(item: Node | Link)`

`set_node_type`

`set_node_editable`

`set_node_initial_value`

`set_link_formula`
