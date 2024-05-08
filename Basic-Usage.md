# View Modes

## Edit

The *Edit* view is the one where you can add nodes and links, change their values and formulae, and configure the functionality of your flowsheet.

[[https://github.com/IMP1/flowsheet/wiki/images/empty_project.png|Flowsheet Edit-View screenshot]]

### Adding Nodes

To add a node, press on the button on the left of the screen (the one with a plus sign in a circle), and then click somewhere in the sheet to add the node there.

### Adding Links

To add a link between two nodes, press-and-hold on the outgoing connector of a node (the white circle its right side), and drag to the incoming connector of another node.

> [!IMPORTANT]  
> Flowsheet doesn't allow loops of connections.

### Selecting Items

Click on a node or link to select it. Information about the selected node or link is shown in the top bar of the sheet.

### Editing Nodes

In the top bar with a node selected, there are several options for editing the node. From left to right these are as follows.

  - You can change its data type from the dropdown list. See [[Nodes#Types]] for more information on the different types.  
  - You can change its initial value.  
  - You can toggle whether it is editable by the user.  
  - ~~You can reorder its incoming links.~~ (Coming soon)
  - ~~You can duplicate it.~~ (Coming soon)
  - You can delete it.

### Editing Links

In the top bar with a link selected, there are several options for editing the link. From left to right these are as follows.

  - You can change its formula. See [[Links#Formulae]] for more information on editing links' formulae.  
  - ~~You can duplicate it.~~ (Coming soon)
  - You can delete it.  

> [!NOTE]  
> Changing the formulae of a link connecting to an editable node might not be obvious that its value is changing.

## Style

The *Style* view is the one where you can change the appearance of your nodes, links, and the background of the sheet.

[[https://github.com/IMP1/flowsheet/wiki/images/styling_view.png|Flowsheet Style-View screenshot]]

The selected item's visual aspects can be edited.

### Styling the Sheet

The top button in the left-side menu selects the sheet itself for styling.
Here you can select the background colour and/or the background image. See [[Styles#Images]] for more information on managing background images.

### Styling Nodes

The second button down in the left-side menu selects the default node styles.
Here you can set the different properties that will apply to all nodes, unless they individually override that property.
See [[Styles#Node-Styles]] for information on the different node styles.

Selecting a node while in the Style view will bring up that node's style properties, and allows you to override any style properties.

### Styling Links

The third button down in the left-side menu selects the default link styles.
Here you can set the different properties that will apply to all links, unless they individually override that property.
See [[Styles#Link-Styles]] for information on the different link styles.

Selecting a link while in the Style view will bring up that link's style properties, and allows you to override any style properties.

### Importing Resources

The fourth button down in the left-side menu will open the folder that Flowsheet searches for any images and fonts in your file manager. You can organise these files however you want.

## Test

The *Test* view is the one where you can use your flowsheet without any of the Edit or Style elements getting in the way.

[[https://github.com/IMP1/flowsheet/wiki/images/simple_project_test_view.png|Flowsheet Test-View screenshot]]


