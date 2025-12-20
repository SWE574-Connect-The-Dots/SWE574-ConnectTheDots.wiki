Test Case 1: Calculate Distance Between Nodes in Space Map

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as regular user | Home page displayed | - |
| Navigate to Space with nodes (Space ID: 100) | Space detail page displayed | - |
| Click "Space Actions" button | Drop down list appears | - |
| Click "Show Space Map" button on the drop down list | Space map modal opens | - |
| Wait for map to load | Map displayed with space location centered | - |
| Check nodes with location data | Green node markers displayed on map | - |
| Click first node marker (Node A) | Node marker turns red, selected state shown | - |
| Verify selection indicator | Popup shows "✓ Selected for distance calculation" | - |
| Click second node marker (Node B) | Node marker turns red, both nodes selected | - |
| Check distance line appears | Red polyline connects Node A and Node B | Passed |
| Verify distance label | Midpoint label shows distance in km (e.g., "15.3 km") | Passed |
| Select third node (Node C) | Distance lines drawn between all pairs: A-B, B-C, A-C | Passed |
| Verify multiple distances | All three distance labels visible at connection midpoints | Passed |
| Click selected node to deselect | Node returns to green, associated distance lines removed | Passed |

Test Case 2: Map Marker Clustering with Multiple Spaces

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as regular user | Home page displayed | - |
| Create 3 spaces in same city: "Berlin, Germany" | Three spaces created with same city | - |
| Navigate to Map by clicking the Map button on the header | Map view loads and geocodes all spaces | - |
| Check marker display for Berlin spaces | Red cluster marker with count "3" displayed | - |
| Verify cluster animation | Pulse animation visible on main cluster marker | - |
| Check cluster member offsets | Individual green markers slightly offset around main cluster | - |
| Click main cluster marker (red) | Popup shows first space details | - |
| Click offset green marker | Popup shows corresponding cluster member space | - |
| Zoom in on cluster | Markers separate as zoom level increases | - |
| Create space 10km away in Berlin suburbs | New marker should be separate, not clustered | - |
| Verify clustering distance logic | Only spaces <5km or same exact city are clustered | Passed |


Test Case 4 : Map View with No Location Data

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as regular user | Home page displayed | - |
| Create space without location data | Space created with null city/country | - |
| Navigate to Map View | Map view loads successfully | - |
| Check geocoding process | Geocoding skipped for spaces without location | - |
| Verify space not displayed on map | No marker appears for space without coordinates | - |
| Check error handling | No errors logged for missing location data | - |
| View Space Analytics page | Location section shows "Location not specified" | - |
| Edit space to add location | Add city "Paris", country "France" | - |
| Return to Map View | Space now visible after geocoding | - |
| Verify geocoding triggered | Nominatim API called for new location | - |
| Confirm marker displayed | Space marker appears at Paris coordinates | Passed |

Test Case 5: Display All Spaces on Map View

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as regular user | Home page displayed | - |
| Navigate to Map View from Map button on left corner of the page | Map view page loads | - |
| Wait for initial map render | World map displayed with default view | - |
| Check loading indicator | "Fetching collabration spaces.." progress message shown | - |
| Wait for geocoding completion | All spaces with location data geocoded | - |
| Check map markers displayed | Blue pin markers appear for single spaces | - |
| Verify clustered spaces | Red cluster markers with count shown for nearby spaces | - |
| Check cluster within 5km radius | Spaces within 5km grouped together | - |
| Verify same city clustering | Spaces in same city grouped even if >5km apart | - |
| Click on single space marker | Popup opens with space details | - |
| Verify spaces in the left list | Title, description, location shown for spaces | - |
| Click one of the spaces from the left menu | Navigate to space detail page | Passed |


