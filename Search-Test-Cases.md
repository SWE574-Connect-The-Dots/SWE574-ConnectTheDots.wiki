# GRAPH SEARCH MANUAL TEST CASES

## Test Environment
- **URL**: http://13.60.88.202:3000/spaces/8
- **Space title**: The High Renaissance and Rivalries Within
- **Prerequisites**: Logged in user who can open Space #8
- **Test Credentials**: username: `batuhancomert`, password: `12345678`

| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| In "Advanced Graph Search", click the "Select Nodes" dropdown | The node dropdown opens | - |
| In the "Search nodes..." input, type "Leonardo" | The list shows "Leonardo da Vinci" | - |
| Check the checkbox for "Leonardo da Vinci" | "Leonardo da Vinci" is selected | - |
| Click outside the dropdown to close it | The node dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (10)" and "Edges (14)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |

#### Expected Nodes (10)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 48: Lorenzo de' Medici
- 50: Mona Lisa
- 51: The Last Supper
- 59: High Renaissance
- 61: Ginevra de' Benci
- 62: cheese

#### Expected Edges (14)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 62: Leonardo da Vinci -[manufacturer]-> cheese

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| In "Advanced Graph Search", click the "Select Nodes" dropdown | The node dropdown opens | - |
| In the "Search nodes..." input, type "Leonardo" | The list shows "Leonardo da Vinci" | - |
| Check the checkbox for "Leonardo da Vinci" | "Leonardo da Vinci" is selected | - |
| Click outside the dropdown to close it | The node dropdown closes | - |
| In "Relation Depth", select "2 Levels" | "Relation Depth" is set to "2 Levels" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (16)" and "Edges (21)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |

#### Expected Nodes (16)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 55: Sistine Madonna
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 66: Leo XIII

#### Expected Edges (21)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 66: Raphael -[patron of]-> Leo XIII

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci

| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Edge Types" dropdown | The edge types dropdown opens | - |
| In the "Search edge types..." input, type "student" | The list shows "student of" | - |
| Check the checkbox for "student of" | "student of" is selected | - |
| Click outside the dropdown to close it | The edge types dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (5)" and "Edges (4)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |

#### Expected Nodes (5)
- 42: Leonardo da Vinci
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 63: Donato Bramante

#### Expected Edges (4)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 63: Raphael -[student of]-> Donato Bramante

#### Nodes With Yellow Tick Badge
- None

#### Matched (Animated) Edges
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 39: Raphael -[student of]-> Pietro Perugino
- 63: Raphael -[student of]-> Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Edge Types" dropdown | The edge types dropdown opens | - |
| In the "Search edge types..." input, type "student" | The list shows "student of" | - |
| Check the checkbox for "student of" | "student of" is selected | - |
| Click outside the dropdown to close it | The edge types dropdown closes | - |
| In "Relation Depth", select "2 Levels" | "Relation Depth" is set to "2 Levels" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (16)" and "Edges (22)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |

#### Expected Nodes (16)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 50: Mona Lisa
- 51: The Last Supper
- 55: Sistine Madonna
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (22)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII

#### Nodes With Yellow Tick Badge
- None

#### Matched (Animated) Edges
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 39: Raphael -[student of]-> Pietro Perugino
- 63: Raphael -[student of]-> Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Properties" dropdown | The properties dropdown opens | - |
| In the "Search properties..." input, type "P106" | The list shows property "P106" | - |
| Check the checkbox for "P106" | Property "P106" is selected | - |
| Click outside the dropdown to close it | The properties dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (17)" and "Edges (23)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (17)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 55: Sistine Madonna
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (23)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 48: Lorenzo de' Medici
- 63: Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Properties" dropdown | The properties dropdown opens | - |
| In the "Search properties..." input, type "P106" | The list shows property "P106" | - |
| Check the checkbox for "P106" | Property "P106" is selected | - |
| Click outside the dropdown to close it | The properties dropdown closes | - |
| In "Relation Depth", select "2 Levels" | "Relation Depth" is set to "2 Levels" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (21)" and "Edges (29)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (21)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 52: Sistine Chapel ceiling
- 53: The School of Athens
- 55: Sistine Madonna
- 56: Florence
- 58: Vatican City
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (29)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 47: House of Medici -[location]-> Florence
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 54: Sistine Chapel ceiling -[commissioned by]-> Julius II
- 55: Sistine Chapel ceiling -[location]-> Vatican City
- 56: The School of Athens -[paid for]-> Julius II
- 57: The School of Athens -[location]-> Vatican City
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII
- 67: Leo XIII -[employer]-> Vatican City

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 48: Lorenzo de' Medici
- 63: Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Properties" dropdown | The properties dropdown opens | - |
| In the "Search properties..." input, type "instance of" | The list shows property "instance of" | - |
| Check the checkbox for "instance of" | Property "instance of" is selected | - |
| Click outside the dropdown to close it | The properties dropdown closes | - |
| Click the "Property Values" dropdown | The property values dropdown opens | - |
| Leave the top selector as "All Properties" | "All Properties" is selected | - |
| In the "Search values..." input, type "human" | The list shows value "human" | - |
| Check the checkbox for value "human" | Value "human" is selected | - |
| Click outside the dropdown to close it | The property values dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (20)" and "Edges (28)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (20)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 52: Sistine Chapel ceiling
- 53: The School of Athens
- 55: Sistine Madonna
- 58: Vatican City
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (28)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 54: Sistine Chapel ceiling -[commissioned by]-> Julius II
- 55: Sistine Chapel ceiling -[location]-> Vatican City
- 56: The School of Athens -[paid for]-> Julius II
- 57: The School of Athens -[location]-> Vatican City
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII
- 67: Leo XIII -[employer]-> Vatican City

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 63: Donato Bramante
- 66: Leo XIII


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| Click the "Select Properties" dropdown | The properties dropdown opens | - |
| In the "Search properties..." input, type "instance of" | The list shows property "instance of" | - |
| Check the checkbox for "instance of" | Property "instance of" is selected | - |
| Click outside the dropdown to close it | The properties dropdown closes | - |
| Click the "Property Values" dropdown | The property values dropdown opens | - |
| Leave the top selector as "All Properties" | "All Properties" is selected | - |
| In the "Search values..." input, type "human" | The list shows value "human" | - |
| Check the checkbox for value "human" | Value "human" is selected | - |
| Click outside the dropdown to close it | The property values dropdown closes | - |
| In "Relation Depth", select "2 Levels" | "Relation Depth" is set to "2 Levels" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (23)" and "Edges (31)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (23)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 52: Sistine Chapel ceiling
- 53: The School of Athens
- 54: The Creation of Adam
- 55: Sistine Madonna
- 56: Florence
- 57: Rome
- 58: Vatican City
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (31)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 47: House of Medici -[location]-> Florence
- 48: Vatican City -[location]-> Rome
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 54: Sistine Chapel ceiling -[commissioned by]-> Julius II
- 55: Sistine Chapel ceiling -[location]-> Vatican City
- 56: The School of Athens -[paid for]-> Julius II
- 57: The School of Athens -[location]-> Vatican City
- 58: The Creation of Adam -[part of]-> Sistine Chapel ceiling
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII
- 67: Leo XIII -[employer]-> Vatican City

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 63: Donato Bramante
- 66: Leo XIII


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| In "Advanced Graph Search", click the "Select Nodes" dropdown | The node dropdown opens | - |
| In the "Search nodes..." input, type "Leonardo" | The list shows "Leonardo da Vinci" | - |
| Check the checkbox for "Leonardo da Vinci" | "Leonardo da Vinci" is selected | - |
| Click outside the dropdown to close it | The node dropdown closes | - |
| Click the "Select Edge Types" dropdown | The edge types dropdown opens | - |
| In the "Search edge types..." input, type "student" | The list shows "student of" | - |
| Check the checkbox for "student of" | "student of" is selected | - |
| Click outside the dropdown to close it | The edge types dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (11)" and "Edges (15)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (11)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 48: Lorenzo de' Medici
- 50: Mona Lisa
- 51: The Last Supper
- 59: High Renaissance
- 61: Ginevra de' Benci
- 63: Donato Bramante

#### Expected Edges (15)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci

#### Matched (Animated) Edges
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 39: Raphael -[student of]-> Pietro Perugino
- 63: Raphael -[student of]-> Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| In "Advanced Graph Search", click the "Select Nodes" dropdown | The node dropdown opens | - |
| In the "Search nodes..." input, type "Leonardo" | The list shows "Leonardo da Vinci" | - |
| Check the checkbox for "Leonardo da Vinci" | "Leonardo da Vinci" is selected | - |
| Click outside the dropdown to close it | The node dropdown closes | - |
| Click the "Select Edge Types" dropdown | The edge types dropdown opens | - |
| In the "Search edge types..." input, type "student" | The list shows "student of" | - |
| Check the checkbox for "student of" | "student of" is selected | - |
| Click outside the dropdown to close it | The edge types dropdown closes | - |
| In "Relation Depth", select "2 Levels" | "Relation Depth" is set to "2 Levels" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (17)" and "Edges (23)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (17)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 55: Sistine Madonna
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (23)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci

#### Matched (Animated) Edges
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 39: Raphael -[student of]-> Pietro Perugino
- 63: Raphael -[student of]-> Donato Bramante


| STEP | EXPECTED BEHAVIOR | RESULT |
| --- | --- | --- |
| Navigate to http://13.60.88.202:3000/spaces/8 | Space detail page "The High Renaissance and Rivalries Within" is displayed | - |
| Scroll to the "Advanced Graph Search" section | The "Advanced Graph Search" section is visible | - |
| If the "Clear" button is visible, click "Clear" | All Advanced Graph Search selections are cleared | - |
| In "Advanced Graph Search", click the "Select Nodes" dropdown | The node dropdown opens | - |
| In the "Search nodes..." input, type "Leonardo" | The list shows "Leonardo da Vinci" | - |
| Check the checkbox for "Leonardo da Vinci" | "Leonardo da Vinci" is selected | - |
| Click outside the dropdown to close it | The node dropdown closes | - |
| Click the "Select Properties" dropdown | The properties dropdown opens | - |
| In the "Search properties..." input, type "P106" | The list shows property "P106" | - |
| Check the checkbox for "P106" | Property "P106" is selected | - |
| Click outside the dropdown to close it | The properties dropdown closes | - |
| In "Relation Depth", select "1 Level" | "Relation Depth" is set to "1 Level" | - |
| Click the "Search Graph" button | The button text changes to "Searching..." while the request is in progress | - |
| Wait for the search to complete | The "Graph Search Results" panel is shown with "Nodes (17)" and "Edges (23)" | - |
| Verify the graph contains exactly these nodes | See "Expected Nodes" below | - |
| Verify the graph contains exactly these edges | See "Expected Edges" below | - |
| Verify which nodes show the yellow tick badge | See "Nodes With Yellow Tick Badge" below | - |


#### Expected Nodes (17)
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 47: Julius II
- 48: Lorenzo de' Medici
- 49: House of Medici
- 50: Mona Lisa
- 51: The Last Supper
- 55: Sistine Madonna
- 59: High Renaissance
- 60: workshop
- 61: Ginevra de' Benci
- 63: Donato Bramante
- 64: St. Peter's Basilica
- 66: Leo XIII

#### Expected Edges (23)
- 36: Leonardo da Vinci -[student of]-> Andrea del Verrocchio
- 37: Michelangelo -[rival of]-> Leonardo da Vinci
- 38: Raphael -[influenced by]-> Leonardo da Vinci
- 39: Raphael -[student of]-> Pietro Perugino
- 40: Michelangelo -[rival of]-> Raphael
- 41: Lorenzo de' Medici -[sponsor]-> Leonardo da Vinci
- 42: Lorenzo de' Medici -[sponsor]-> Michelangelo
- 43: Lorenzo de' Medici -[sponsor]-> Raphael
- 44: Julius II -[sponsor]-> Michelangelo
- 45: Julius II -[sponsor]-> Raphael
- 46: Lorenzo de' Medici -[member of]-> House of Medici
- 49: Leonardo da Vinci -[part of]-> High Renaissance
- 50: Michelangelo -[part of]-> High Renaissance
- 51: Raphael -[part of]-> High Renaissance
- 52: Leonardo da Vinci -[creator]-> Mona Lisa
- 53: Leonardo da Vinci -[creator]-> The Last Supper
- 59: Sistine Madonna -[creator]-> Raphael
- 60: Andrea del Verrocchio -[has a]-> workshop
- 61: Leonardo da Vinci -[tried new techniques with]-> Ginevra de' Benci
- 63: Raphael -[student of]-> Donato Bramante
- 64: Donato Bramante -[architect]-> St. Peter's Basilica
- 65: St. Peter's Basilica -[commissioned by]-> Julius II
- 66: Raphael -[patron of]-> Leo XIII

#### Nodes With Yellow Tick Badge
- 42: Leonardo da Vinci
- 43: Michelangelo
- 44: Raphael
- 45: Andrea del Verrocchio
- 46: Pietro Perugino
- 48: Lorenzo de' Medici
- 63: Donato Bramante


