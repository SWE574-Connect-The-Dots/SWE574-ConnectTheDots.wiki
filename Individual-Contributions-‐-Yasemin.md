# Advanced Graph Search

## Related Requirements: 
### In App Search:
1.5.4. The system shall provide advanced search functionality within spaces that allows users to construct complex queries using node properties, edge properties and specifying relation level between queries.

1.5.5. The system shall display advanced search results in a graph layout which highlights the path between results and a list of results including nodes, edges and properties.

## Description
In the space graph, the system must be provide search based on the node, edge, property and if property is selected including property value. In order to achieve this, graph database Neo4j is deployed & implemented to application. Neo4j is running on a different ec2 instance(different server), while the node creation/update/delete or space creation/delete/update does the same to both PostgreSQL and Neo4j. Means the data both stored in graph database and structured database. In the application, node, edge, property and if property selected property value can be search with multiple different combinations or each of them can be searched individually.

## Related Issues

Graph Database Implementation : [#206](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/206)

Postgresql to Neo4j Migration : [#246](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/246)

Highligting the Graph Search Result : [#247](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/247)

Search bar of Dropdown Checklist and Graph Search Results : [#248] (https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/248)

## URLS

Neo4j Deployment : `http://13.60.235.0:7474/browser/`   -> Click Database from the left corner

Pull Request : https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/245
 
The important source code in the pull request is the neo4j_db : [Link to source code in pr](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/245/files#diff-f93663f0219981e89f489595bca03de2cf32ecdd8861d657f59cf8cc0d0760e0) -> Click to load diff 

In order to use the current data in the postgresql, migration to the neo4j is necessary script is migrate_to_neo4j : [Link to source code in pr](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/245/files#diff-b50e59d992f5c45b0fe2e27ab98d820864e62e3909fe6b6f686dd6b3af7fc2a6)


## Development Process
Neo4j is deployed on AWS EC2 with using the same security group of test and production servers. In this way, instances are able to communicate without extra network configuration.

Accessable in : Neo4j Deployment : `http://13.60.235.0:7474/browser/` 

<img width="1586" height="307" alt="Screenshot from 2025-12-20 21-51-49" src="https://github.com/user-attachments/assets/176945b2-8ee3-4adb-bfca-bc28eb3b11b5" />

One of the major blocker was our previous data was in postgresql and creating that much data from scratch for Neo4j will be to be taking too much time. In order to solve this blocker, I migrated the data from our production server's (13.60.88.202:5432) postgresql to neo4j. For this purpose migrate_to_neo4j.py is used : https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/blob/main/backend/migrate_to_neo4j.py

The below example shows previously created space's migrated version to Neo4j.

<img width="575" height="395" alt="Screenshot from 2025-12-20 21-57-20" src="https://github.com/user-attachments/assets/d3177719-4f62-4ca1-8a72-3851eaf692ae" />

The space,node,edge and property functionality in the Neo4j side is the same as the PostgreSQL side. While saving/deleting/updating something on the postgresql side (e.g : node creation,space deletion) the same operation is applied to neo4j. The mapping between postgresql with neo4j is done by the node_id See the source code: [Line 45, neo4j_db.py](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/blob/main/backend/api/neo4j_db.py)

For example for the synronized node creation to both postgresql and noeo4j see the source code : [Line 598-631 views.py](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/blob/main/backend/api/views.py)

Another example the edge creation, see the source code: [Line 698-715 view.py](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/blob/main/backend/api/views.py)

For the graph searching algorithm, the logic is:

1- If only node selected -> Depth 1-5 brings the neighbours of the node. The nodes directly connected to the searched node are in the depth 1.

2- If only edge selected -> The nodes connected to the edge source and the target (->) are in the depth level 1. If the depth level is increased, it is going to be showing the edge + node duo for the previously connected node.

3- If both edge and node selected it is basically the previous 2 logics merged version. 

4- For the only property search, if any node is containing that property is it going to be highlighted with green and label of "Property" onder the node. The depth is applicable for the only property search.

5- For the property value search, selection of the property is a must, if any node is containing that property value, those nodes are going to be highlited with yellow and label of "Property Value" under the node. In this case, even a node has the same property but different property value those nodes are not showing. Only the exact match of nodes contains property and property value duo are shown in the subgraph. Depth is applicable for the property value search since the value is directly points to a node.

For the code version of the algorithm see the source code : [Line 257-418, neo4j_db.py](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/blob/main/backend/api/neo4j_db.py)

## Advanced Graph Search Demo

### Node Search & Depth Logic

Only 1 node is selected from the graph, the below image show the depth 1, means directly connected nodes to the searched node. The searched node has a yellow indicator on the upper right.

<img width="1375" height="823" alt="Screenshot from 2025-12-20 22-33-24" src="https://github.com/user-attachments/assets/2435e0cc-bcd4-40c2-b72b-eef1140b7371" />

Under the subgraph,as searched query results nodes, edges, properties are also listed.

<img width="1246" height="584" alt="Screenshot from 2025-12-20 22-35-18" src="https://github.com/user-attachments/assets/df1a245c-5ad1-4808-b620-cfe192808f94" />

When the depth is 2, the subgraph will be include the neighbours of the first level nodes 

<img width="1323" height="849" alt="Screenshot from 2025-12-20 22-37-44" src="https://github.com/user-attachments/assets/24a65d4d-537d-409f-b348-bde3254dc1f9" />

Same logic is applicable for the other depth levels.

### Edge Search & Depth Logic

Only 1 edge is selected with depth level 1. The graph show the source and target nodes of the searched edge. The searched edge is indicated with red in the subgraph

<img width="1298" height="835" alt="Screenshot from 2025-12-20 22-39-04" src="https://github.com/user-attachments/assets/dfa0394a-5e55-49f5-beb6-d87bb4422588" />

In the depth level 2, the next edge and node duo is also included to the subgraph. For example the "radio operator" was in the level 1 as one of the direct connection of the edge. Since the below example is the depth 2, while in edge and North America node is included to the subgraph. Same logic applies to the other levels.

<img width="1315" height="851" alt="Screenshot from 2025-12-20 22-40-22" src="https://github.com/user-attachments/assets/3bfc88e2-22fd-42bd-a579-8fdde177f4ca" />

### Propert Search & Depth Logic

If only a property is selected, graph will be showing the nodes if that property is in that node. 

<img width="1331" height="858" alt="Screenshot from 2025-12-20 22-43-13" src="https://github.com/user-attachments/assets/6ddcb98e-ce1e-4580-ad5a-3c62fd713cf5" />

If also property value is selected along with the property, the subgraph will be showing the node if node has that property value. If any other node is containing the property but not the property value those are ignored.

<img width="1300" height="845" alt="Screenshot from 2025-12-20 22-49-45" src="https://github.com/user-attachments/assets/d43c9dd5-383a-4027-8cd1-64a2522396c4" />

# CI/CD Pipeline 

<img width="1781" height="807" alt="Screenshot from 2025-12-20 23-11-55" src="https://github.com/user-attachments/assets/bdf52904-51a3-425e-ab86-a37e7fb353b1" />

## Related Requirements

### Reliability:
2.2.1. The system shall ensure 99.9% uptime.

### System Architecture:
3.1.1. The system shall be available as a web & Android application.
3.1.4. The system shall have two different deployment environments: one for development & testing and one for production.
3.1.5. The system shall be deployed on an AWS EC2 Instance.
3.1.6. The system for the Android client shall be distributed as an APK through Firebase App Distribution.


## Description
In order to main quality code, versioning, continues improvement and continues deployment CI/CD pipelines are builded as one of the first steps of the project. Since the pipelines are always evaluating, and making the deployment phase automatically, a deployment of the version of the application was never a problem.

## Related Issues

Set Up CI Pipeline : [#1](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/1)

Implement Code Coverage Reporting : [#72](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/72)

EC2 Instance IP Update : [#106](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/106)

Migration Index Conflict : [#161](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/161)

Resource Increase on the test and production servers : [#242](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/242)
## URLS

Currently there are 6 different pipelines are in the use, 3 for the web application (feature,develop and main) and 3 for the mobile application (feature,develop and main)

See the github pipelines in : [.github/workflows](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/tree/main/.github/workflows)

## Development Process

### Web:
For the web application 2 different AWS EC2 instance are created in order to maintaing always working code on the production server.

Test: `16.171.44.79:3000`

Prod: `13.60.88.202:3000`

If develop branch or main branch is triggered by push, the code will be tested for the followings:

* Django migration conflicts (only for develop)
* Unit tests
* If the application is able to run with the docker compose
* Smoke tests
 
If those testing stages are passed, then , ci will whilelist of the current runner's ip on the AWS security group, pulls the current repository to server than runs it via docker-compose.

During the CI, the tests results are commented on the action run.

### Mobile:

For the feature,develop and main branch if anything under the mobile/ folder or the directly the ci/cd's itself, the mobile pipelines are triggered(depends on the branch).

For the feature branch : alfa tagged .apk is builded
For the develop branch : beta tagged .apk is builded

And for the main, directly builded with the commit sha.

The below example shows the beta one(no issue task for the develop branch push that is why starts with unknown):

<img width="1819" height="906" alt="Screenshot from 2025-12-20 23-13-01" src="https://github.com/user-attachments/assets/474b469d-8963-473b-8d31-ad95f46399e5" />

Test results for each run:

<img width="1815" height="935" alt="Screenshot from 2025-12-20 23-17-13" src="https://github.com/user-attachments/assets/462a25db-8b94-4b01-a042-f9d11de868fe" />

Code coverage for each run(only web):

<img width="1801" height="1009" alt="Screenshot from 2025-12-20 23-17-43" src="https://github.com/user-attachments/assets/6dfb56d0-5721-4a8b-b77b-e320409b6d24" />


# Other Works:

Admin Dashboard (Backoffice Analytics):

Issue : [#145](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/145)

(Currently not working on django, can be checked from grafana) 

Grafana: http://13.60.88.202:3001/dashboards

Space Analytics:

<img width="1813" height="1003" alt="Screenshot from 2025-12-20 23-24-01" src="https://github.com/user-attachments/assets/bafc239e-19f9-45b6-819c-d23b60cb8784" />

Issue : [#121](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/121)

URL: http://13.60.88.202:3000/spaces/1/analytics
Geolocation Implementation and Map Visualization : 

<img width="1818" height="980" alt="Screenshot from 2025-12-20 23-25-38" src="https://github.com/user-attachments/assets/63b3c87c-73c8-4c72-9fd1-40f96d226924" />


Issue : [#113](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/113)

