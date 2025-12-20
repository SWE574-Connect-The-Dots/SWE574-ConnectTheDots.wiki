### **Adding Nodes from Wikidata**

### **Prerequisites**

- You must be a collaborator of the space to add nodes
- The space must not be archived
- You must be logged in to the system

### **Step-by-Step Instructions**

1. **Navigate to Space Details**
    - Open the space where you want to add a node
    - The "Add Node from Wikidata" section is visible in the left panel (only for collaborators)
2. **Search for a Wikidata Entity**
    - Enter a search term in the search field (e.g., "Albert Einstein", "Paris")
    - Click the "Search" button or press Enter
    - The system will query Wikidata and display matching entities in a dropdown list
3. **Select an Entity**
    - From the dropdown list, select the entity you want to add
    - Each entry shows the entity's label and description (e.g., "Albert Einstein (German theoretical physicist)")
    - Once selected, the entity's available properties will be loaded and displayed
4. **Select Properties**
    - A list of available properties from Wikidata will be displayed
    - Properties are automatically grouped by property ID for better organization
    - Use the search box above the property list to filter properties by name or ID
    - Click on individual properties to select or deselect them
    - Selected properties are highlighted
    - You can use "Select All Properties" checkbox at the top to select/deselect all properties at once
    - You can also select/deselect entire property groups using the group headers
    - Properties show their values (text, numbers, or links to other Wikidata entities)
5. **Optional: Connect to Existing Node**
    - If you want to create a connection (edge) to an existing node:
        - **Select Target Node**: Choose an existing node from the "Connect To Node" dropdown
        - **Set Edge Direction**: Use the direction toggle button to choose:
            - "New → Existing": The new node points to the existing node
            - "Existing → New": The existing node points to the new node
        - **Set Edge Label**:
            - Use the PropertySearch component to search for a Wikidata property
            - Or manually enter a descriptive label for the relationship
            - The label describes the relationship (e.g., "born in", "located in", "author of")
6. **Optional: Add Location Data**
    - Click "Add Location" to expand the location section
    - You can specify location information for the node:
        - **Country**: Select from a dropdown list of countries
        - **City**: Select from a dropdown list (populated based on selected country)
        - **District**: Select from a dropdown list (populated based on selected city)
        - **Street**: Select from a dropdown list (populated based on selected district)
        - **Coordinates**: Manually enter latitude and longitude (optional)
        - **Location Name**: Enter a descriptive location name (optional)
    - Location data is optional and can be added later when editing the node
7. **Create the Node**
    - Click the "Add Node with Edge" button
    - The system will:
        - Create the node with selected properties
        - Create the edge connection if specified
        - Save location data if provided
        - Create a graph snapshot
        - Refresh the graph visualization
    - A success message will confirm the node was added
    - The page will automatically reload to show the new node in the graph
8. **View the New Node**
    - The graph will refresh and display your new node
    - If you created a connection, you'll see an edge between the nodes
    - Click on the node to view its details

### **Notes**

- If you're not a collaborator, you'll see a message prompting you to join the space
- If the space is archived, you cannot add nodes
- You can add a node without connecting it to any existing node (standalone node)
- Properties are fetched from Wikidata and may take a moment to load
- Location data can be added or modified later through node editing

---

### **Editing Node Details**

### **Opening Node Details**

1. **Click on a Node**
    - Click any node in the graph visualization
    - The Node Detail modal will open, displaying comprehensive information about the node

### **Node Information Display**

The modal shows:

- **Node Label**: The name/title of the node
- **Wikidata ID**: If the node is from Wikidata, its unique identifier (clickable link)
- **Description**: Brief description of the entity
- **Node Images**: If available, images from Wikidata are displayed with navigation controls
- **Current Properties**: All properties currently associated with the node, grouped by property ID
- **Location Information**: Country, city, district, street, and coordinates (if available)

### **Viewing Node Images**

- If the node has images from Wikidata, they are displayed in a carousel
- Use arrow buttons or keyboard arrows (← →) to navigate between images
- Images are loaded from Wikimedia Commons

### **Managing Node Properties**

1. **View Current Properties**
    - Properties are displayed in collapsible groups by property ID
    - Each property shows:
        - Property label and ID (e.g., "Date of Birth (P569)")
        - Property value (text, number, or link to another Wikidata entity)
        - Delete button with cross icon to remove individual properties
    - Click on property groups to expand/collapse them
2. **Add or Modify Properties**
    - Scroll to the "Edit Node Properties" section
    - Click the section header to expand it
    - A search box allows you to filter available properties
    - Available properties are displayed in a grouped list:
        - Properties are grouped by property ID
        - Each group can be selected/deselected as a whole
        - Individual properties within groups can be selected/deselect
        - Use "Select All Properties" to select/deselect everything
    - Click on properties to select or deselect them
    - Selected properties are highlighted
    - Click "Save Properties" to apply your changes
    - The node properties will be updated and the graph will refresh
3. **Delete Individual Properties**
    - Find the property you want to remove in the "Current Properties" section
    - Click the delete button with cross icon next to the property
    - The property will be removed from the node

### **Managing Node Location**

1. **View Current Location**
    - Location information is displayed in the node details
    - Shows country, city, district, street, coordinates, and location name (if available)
2. **Edit Location**
    - Click "Edit Location" button to enter edit mode
    - You can modify:
        - **Country**: Select from dropdown (changing country resets city, district, and street)
        - **City**: Select from dropdown (populated based on country, changing city resets district and street)
        - **District**: Select from dropdown (populated based on city, changing district resets street)
        - **Street**: Select from dropdown (populated based on district)
        - **Coordinates**:
            - Manually enter latitude and longitude
            - Or use "Get Coordinates from Address" to automatically geocode the address
            - Or use "Get Address from Coordinates" to reverse geocode coordinates
    - Click "Save Location" to save changes
    - Click "Cancel" to discard changes
    - If you close the modal with unsaved changes, you'll be prompted to save
3. **Geocoding Features**
    - **Forward Geocoding**: Enter address components and click "Get Coordinates from Address" to find latitude/longitude
    - **Reverse Geocoding**: Enter coordinates and click "Get Address from Coordinates" to find address details
    - These features use OpenStreetMap's service

### **Managing Node Connections (Edges)**

1. **View Current Connections**
    - The "Connections" section shows all nodes connected to this node
    - Displays:
        - Connected node labels
        - Edge labels (relationship types)
        - Direction indicators (→)
    - Click on a connected node label to navigate to that node's details
2. **Add a New Connection**
    - Scroll to the "Add Connection" section
    - **Select Target Node**: Choose a node from the dropdown (only shows nodes not already connected)
    - **Set Direction**: Toggle to choose:
        - "Current → Selected": Current node points to selected node
        - "Selected → Current": Selected node points to current node
    - **Set Edge Label**:
        - Use PropertySearch to find a Wikidata property
        - Or enter a custom label describing the relationship
    - Click "Add Connection" to create the edge
    - The connection will appear in the graph and connections list
3. **View Edge Details**
    - Click on any edge in the graph to open the Edge Detail modal
    - See "Managing Edges" section below for details

### **Deleting a Node**

1. **Access Danger Zone**
    - Scroll to the bottom of the Node Detail modal
    - Find the "Danger Zone" section
2. **Delete the Node**
    - Read the warning message about deletion consequences
    - Click the "Delete Node" button
    - The button will change to red colored "Confirm Deletion" button
    - Click "Confirm Deletion" again to permanently delete the node
    - **Warning**: This action:
        - Permanently removes the node
        - Deletes all edges connected to this node
        - Deletes all properties associated with this node
        - Cannot be undone
    - After deletion, the modal closes and the graph refreshes

### **Additional Features**

- **Report Node**: Click the report button to flag inappropriate content
- **Close Modal**: Click the × button or click outside the modal to close
- **Keyboard Navigation**: Use arrow keys to navigate images when available

---

### **Managing Edges (Relationships)**

### **Opening Edge Details**

1. **Click on an Edge**
    - Click any edge (line connecting two nodes) in the graph visualization
    - The Edge Detail modal will open

### **Edge Information Display**

The modal shows:

- **Connected Nodes**:
    - Source node (where the edge starts)
    - Target node (where the edge ends)
    - Both nodes show their labels and IDs
- **Current Edge Label**: The relationship description
- **Wikidata Property ID**: If the edge uses a Wikidata property, its ID is displayed
- **Direction**: Visual indicator showing which node points to which

### **Editing Edge Label and Direction**

1. **Edit Edge Label**
    - Use the PropertySearch component to search for a Wikidata property
    - Or manually type a descriptive label in the text field
    - The label describes the relationship (e.g., "born in", "located in", "author of", "part of")
2. **Change Edge Direction**
    - Click the direction toggle button to reverse the edge direction
    - The button shows the current direction (e.g., "Node A → Node B")
    - Clicking toggles to the opposite direction (e.g., "Node B → Node A")
    - If an edge already exists in the opposite direction, you cannot toggle (duplicate prevention)
    - An error message will appear if a duplicate edge would be created
3. **Save Changes**
    - Click "Update Label & Direction" to save your changes
    - The edge will be updated in the graph
    - The modal will close automatically
    - The graph will refresh to show the updated edge

### **Deleting an Edge**

1. **Access Danger Zone**
    - Scroll to the bottom of the Edge Detail modal
    - Find the "Danger Zone" section
2. **Delete the Edge**
    - Read the warning message
    - Click the "Delete Edge" button
    - The button will change to "Confirm Deletion" (red)
    - Click "Confirm Deletion" again to permanently delete the edge
    - This action permanently removes the connection between the two nodes and cannot be undone
    - After deletion, the modal closes and the graph refreshes