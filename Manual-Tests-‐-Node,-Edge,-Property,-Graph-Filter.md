### **Test Scenario 1.4.2: Users shall be able to add new nodes by connecting them to existing nodes in a space.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Log in as a registered user: testuser123 | User is authenticated | Pass ✅ | User must be logged in |
| 2 | Navigate to an existing space that user is already joined | Space details page is displayed | Pass ✅ | User should be a collaborator |
| 3 | Verify "Add Node from Wikidata" section is visible | Section is displayed | Pass ✅ | Only visible to collaborators |
| 4 | Enter search term in Wikidata search field: "Albert Einstein" | Search field accepts input | Pass ✅ | Should accept text input |
| 5 | Click "Search" button | Search results are displayed | Pass ✅ | Results should appear in dropdown |
| 6 | Select entity “Albert Einstein (German-born theoretical physicist)” from search results | Entity is selected | Pass ✅ | Entity properties should load |
| 7 | Select properties from available list | Properties are selected | Pass ✅ | Multiple properties can be selected |
| 8 | Select an existing node from "Connect To Node" dropdown | Node is selected | Pass ✅ | Should show all existing nodes |
| 9 | Enter edge label: “born in” | Edge label field accepts input | Pass ✅ | Should accept text or property search |
| 10 | Set edge direction (new → existing or existing → new) | Direction is set | Pass ✅ | Toggle button should work |
| 11 | Click "Add Node with Edge" button | Node and edge are created | Pass ✅ | Success message should appear |
| 12 | Verify graph refreshes | New node appears in graph | Pass ✅ | Graph should update automatically |
| 13 | Verify edge connects new node to existing node | Edge is visible | Pass ✅ | Connection should be displayed |
| 14 | Add node without connecting to existing node | Standalone node is created | Pass ✅ | Node should appear without edge |
| 15 | Verify node appears in node list | Node is listed | Pass ✅ | Should appear in space node list |

### **Test Scenario 1.4.5: A user shall be able to add, delete, or modify nodes in a joined space.**

### **Sub-test: Adding Nodes**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Log in as a collaborator of a space: testuser123 | User is authenticated and has access | Pass ✅ | User must be space collaborator |
| 2 | Navigate to space details page | Space page is displayed | Pass ✅ | Graph should be visible |
| 3 | Add a new node following steps from 1.4.2 | Node is created | Pass ✅ | Node creation should work |
| 4 | Verify node count increases | Node count updates | Pass ✅ | Count should increment |
| 5 | Verify activity stream logs node addition | Activity is logged | Pass ✅ | Should show in activity stream |

### **Sub-test: Modifying Nodes**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Click on an existing node(Michelangelo) in the graph | Node detail modal opens | Pass ✅ | Modal should display node info |
| 2 | Verify node information is displayed | Node details are shown | Pass ✅ | Label, Wikidata ID, properties visible |
| 3 | Expand "Edit Node Properties" section | Section expands | Pass ✅ | Available properties should load |
| 4 | Search for a property using search box: image | Properties are filtered | Pass ✅ | Search should work in real-time |
| 5 | Select additional properties: image | Properties are selected | Pass ✅ | Multiple properties can be selected |
| 6 | Click "Save Properties" button | Properties are updated | Pass ✅ | Success message should appear |
| 7 | Verify graph refreshes | Node updates in graph | Pass ✅ | Graph should reflect changes |
| 8 | Verify updated properties appear in node details | Image property should be visible | Pass ✅ |  |
| 9 | Edit node location | Location editing interface appears | Pass ✅ | Should allow location modification |
| 10 | Update location fields | Location is updated | Pass ✅ | Changes should be saved |
| 11 | Verify activity stream logs modification | Activity is logged | Pass ✅ | Should show update activity |

### **Sub-test: Deleting Nodes**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Click on an existing node in the graph: Medici Bank node in The High Renaissance and Rivalries Within space | Node detail modal opens | Pass ✅ | Modal should display |
| 2 | Scroll to "Danger Zone" section | Section is visible | Pass ✅ | Should be at bottom of modal |
| 3 | Check warning message | Warning is displayed | Pass ✅ | Should explain deletion consequences |
| 4 | Click "Delete Node" button | Button changes to "Confirm Deletion" | Pass ✅ | Two-step confirmation process |
| 5 | Click "Click again to confirm deletion" button | Node is deleted | Pass ✅ | Success message should appear |
| 6 | Verify node is removed from graph | Node disappears | Pass ✅ | Graph should update immediately |
| 7 | Verify all edges connected to node are deleted | Edges are removed | Pass ✅ | Connected edges should be deleted |
| 8 | Verify node count decreases | Node count updates | Pass ✅ | Count should decrement |
| 9 | Verify activity stream logs deletion | Activity is logged | Pass ✅ | Should show deletion activity |
| 10 | Attempt to delete node as non-collaborator | Access denied | Pass ✅ | Should show permission error |
| 11 | Attempt to delete node in archived space | Operation prevented | Pass ✅ | Should show archived space error |

### **Test Scenario 1.4.6: A user shall be able to add or remove a connection between nodes in a joined space.**

### **Sub-test: Adding Connections (Edges)**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Log in as a collaborator: testuser123 | User is authenticated | Pass ✅ | User must have access |
| 2 | Navigate to space with at least 2 nodes: Chicago Bulls History | Space page is displayed | Pass ✅ | Need multiple nodes to connect |
| 3 | Click on a node in the graph: Bad Boys | Node detail modal opens | Pass ✅ | Modal should display |
| 4 | Scroll to "Add Connection" section | Section is visible | Pass ✅ | Should show connection options |
| 5 | Select a target node(Michael Jordan) from dropdown | Node is selected | Pass ✅ | Should only show unconnected nodes |
| 6 | Set edge direction (current → selected or selected → current) | Direction is set | Pass ✅ | Toggle should work |
| 7 | Enter or search for edge label: rival of | Edge label is set | Pass ✅ | Should accept text or property search |
| 8 | Click "Add Connection" button | Edge is created | Pass ✅ | Success message should appear |
| 9 | Verify edge “rival of” appears in graph | Edge is visible | Pass ✅ | Connection should be displayed |
| 10 | Click on the edge in graph | Edge detail modal opens | Pass ✅ | Should show edge information |
| 11 | Verify activity stream logs edge creation | Activity is logged | Pass ✅ | Should show in activity stream |
| 12 | Attempt to create duplicate edge | Can not select same two nodes | Pass ✅ | Should prevent duplicates |

### **Sub-test: Removing Connections (Edges)**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Click on an existing edge “rival of” in the graph “Chicago Bulls History” | Edge detail modal opens | Pass ✅ | Modal should display edge info |
| 2 | Verify edge information is displayed | Source and target nodes shown | Pass ✅ | Should show connected nodes |
| 3 | Scroll to "Danger Zone" section | Section is visible | Pass ✅ | Should be at bottom |
| 4 | Check warning message | Warning is displayed “Deleting this edge will remove the connection between these nodes. This action cannot be undone.” | Pass ✅ | Should explain deletion consequences |
| 5 | Click "Delete Edge" button | Button changes to "Click again to confirm deletion" | Pass ✅ | Two-step confirmation |
| 6 | Click Confirm Deletion button | Edge is deleted | Pass ✅ | Success message should appear |
| 7 | Verify edge is removed from graph | Edge disappears | Pass ✅ | Graph should update |
| 8 | Verify nodes remain in graph | Nodes are still present | Pass ✅ | Only edge should be deleted |
| 9 | Verify activity stream logs deletion | Activity is logged | Pass ✅ | Should show deletion activity |

### **Test Scenario 1.4.7: A user shall be able to create and edit properties associated with nodes within a joined space.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Click on node “Michael Jordan” in the graph “Chicago Bulls History” | Node detail modal opens | Pass ✅ | Modal should display |
| 2 | View "Node Properties" section | Properties are displayed | Pass ✅ | Should show existing properties |
| 3 | Verify properties are grouped by property ID | Properties are grouped | Pass ✅ | Should show grouped organization |
| 4 | Expand "Edit Node Properties" section | Section expands | Pass ✅ | Available properties should load |
| 5 | Search for property: date of birth | Properties are filtered | Pass ✅ | Search should filter in real-time |
| 6 | Select property “date of birth” from available list | Property is selected | Pass ✅ | Should highlight when selected |
| 7 | Select multiple properties | Multiple properties selected | Pass ✅ | Should allow multi-select |
| 8 | Click "Save Properties" button | Properties are added | Pass ✅ | Success message should appear |
| 9 | Verify new properties appear in "Node Properties" | Properties are displayed | Pass ✅ | Should show in grouped format |
| 10 | Click delete button (×) next to “date of birth” property | Property deletion confirmation | Pass ✅ | Property should disappear |
| 11 | Verify graph refreshes after property changes | Graph updates | Pass ✅ | Graph should reflect changes |
| 12 | Verify activity stream logs property changes | Activity is logged | Pass ✅ | Should show update activity |

### **Test Scenario 1.4.8: The system shall allow users to select and modify properties from available Wikidata properties when creating or editing nodes.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to "Add Node from Wikidata" section in space “Chicago Bulls History” | Section is displayed | Pass ✅ | Should be visible to collaborators |
| 2 | Search and select “Dennis Rodman” Wikidata entity | Entity properties load | Pass ✅ | Properties should fetch from Wikidata |
| 3 | Verify available properties are displayed | Properties list appears | Pass ✅ | Should show all available properties |
| 4 | Verify properties show property labels and IDs | Labels and IDs visible | Pass ✅ | Format: "Label (P###)" |
| 5 | Verify properties show their values | Property values displayed | Pass ✅ | Should show text, numbers, or entity links |
| 6 | Select properties “member of sports team”, “place of birth” and “country of citizenship” during node creation | Properties are selected | Pass ✅ | Multiple selection should work |
| 7 | Create node with selected properties | Node is created with properties | Pass ✅ | Properties should be saved |
| 8 | Click on created node | Node detail modal opens | Pass ✅ | Should show node information |
| 9 | Verify selected properties are displayed under “Node Properties” | Properties are shown | Pass ✅ | Should match selected properties |
| 10 | Expand "Edit Node Properties" section | Section expands | Pass ✅ | Available properties should load |
| 11 | Verify additional Wikidata properties are available | More properties shown | Pass ✅ | Should show all Wikidata properties |
| 12 | Select additional property “educated at” | Properties are selected | Pass ✅ | Should allow adding more |
| 13 | Click "Save Properties" | Properties are updated | Pass ✅ | New properties should be added |
| 14 | Verify property values are correctly formatted | Values display correctly | Pass ✅ | Text, numbers, entity links should work |
| 15 | Verify entity property values are clickable links | Links are clickable | Pass ✅ | Should link to Wikidata pages |

### **Test Scenario 1.4.9: The system shall group node properties by their property ids for improved organization and display.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Click on node “Dennis Rodman” with multiple properties | Node detail modal opens | Pass ✅ | Modal should display |
| 2 | View "Node Properties" section | Should show all added properties | Pass ✅ |  |
| 3 | Verify properties are grouped by property ID | Properties are grouped | Pass ✅ | Same property IDs should be grouped |
| 4 | Verify each group shows property label and ID | Group headers visible | Pass ✅ | Format: "Label (P###)" |
| 5 | Verify multiple values for same property are grouped | Values are grouped | Pass ✅ | Same property should show all values |
| 6 | Expand a property group | Group expands | Pass ✅ | Should show all values in group |
| 7 | Collapse a property group | Group collapses | Pass ✅ | Should hide values |
| 8 | View "Edit Node Properties" section | Available properties shown | Pass ✅ | Should display available properties |
| 9 | Verify available properties are also grouped | Properties are grouped | Pass ✅ | Should use same grouping logic |
| 10 | Verify group headers allow select/deselect all | Group selection works | Pass ✅ | Should select all values in group |
| 11 | Select property group “field of work” | All properties in group selected: “wrestling”, “basketball”, “acting” | Pass ✅ | Should highlight all group items |
| 12 | Verify "Select All Properties" works | All properties selected | Pass ✅ | Should select across all groups |

### **Test Scenario 1.4.10: The system shall visually distinguish nodes by applying color coding based on their instance type groups.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to space “The High Renaissance and Rivalries Within” with multiple nodes | Space graph is displayed | Pass ✅ | Graph should show nodes |
| 2 | Verify nodes have different colors based on instance types | Nodes are color-coded | Pass ✅ | Different instance types should have different colors |
| 3 | Check node with instance type "Human" | Node has specific color blue | Pass ✅ | Should match Human color scheme |
| 4 | Check node with instance type "City" | Node has different color orange | Pass ✅ | Should match City color scheme |
| 5 | Check node with instance type "Work" | Node has different color pink | Pass ✅ | Should match Work color scheme |
| 6 | Click on a node | Node detail modal opens | Pass ✅ | Modal should display |
| 7 | Verify instance type information is displayed | Instance type shown | Pass ✅ | Should show type and group |
| 8 | Verify color matches instance type group | Color is consistent | Pass ✅ | Color should match group definition |
| 9 | Verify color coding is accessible | Colors are distinguishable | Pass ✅ | Should work for color-blind users |
| 10 | Check instance type legend  | Legend is displayed | Pass ✅ | Should show color mappings |

### **Test Scenario 1.4.11: The system shall provide filtering functionality that allows users to filter nodes by their instance type.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to space “The High Renaissance and Rivalries Within” with multiple node types | Space graph is displayed | Pass ✅ | Graph should show various node types |
| 2 | Locate instance type filter component on left side of graph | Filter is visible | Pass ✅ | Should be accessible in UI |
| 3 | Select "Human" instance type filter | Filter is applied and highlights only Human nodes | Pass ✅ | Should show only Human nodes |
| 4 | Verify filtered node count is displayed | Count is shown,  “9/22 nodes" | Pass ✅ | - |
| 5 | Select multiple instance types | Multiple filters applied | Pass ✅ | Should highlight nodes of selected types |
| 6 | Deselect all filters | Should highlight all nodes again | Pass ✅ | - |
| 7 | Verify graph updates dynamically | Graph refreshes, should update without page reload | Pass ✅ | - |
| 8 | Verify edge visibility with filtered nodes | Edges adjust | Pass ✅ | Edges should connect visible nodes |

### **Test Scenario 1.4.12: The system shall provide a full-screen mode for the space graph visualization.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to space “The High Renaissance and Rivalries Within” | Space graph is displayed | Pass ✅ | Graph should be visible |
| 2 | Locate "Fullscreen" button | Button is visible on top right of graph | Pass ✅ | - |
| 3 | Click "Fullscreen" button | Graph enters fullscreen mode | Pass ✅ | - |
| 5 | Verify graph controls are accessible in fullscreen | Zoom, pan should work | Pass ✅ | - |
| 6 | Verify nodes and edges are visible | Content is displayed, all elements should be visible | Pass ✅ | - |
| 7 | Click "Exit Fullscreen" button | Fullscreen exits and should return to regular view | Pass ✅ | - |
| 8 | Press Escape key | Fullscreen exits | Pass ✅ | - |
| 10 | Verify no data is lost in fullscreen | All nodes/edges should remain | Pass ✅ | - |