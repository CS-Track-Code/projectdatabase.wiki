Summary, main requirements:

* The DB must be able to grow during the duration of the project.
* The DB must include meaningful categories covering the needs of the project (need of defining a metadata format accordingly).
* The DB must be able to accept queries covering the different needs of consultation of the DB.
* The DB must be consulted and filled.

After our analysis regarding  the comparison (see below) of types of databases, our current decision is to use a NoSQL database. Among the NoSQL technologies explored, we think that **Mongodb **fits with the requirements.

## Comparison
**SQL:**
* Data grow: Only structured data. Can grow vertically. More difficult to grow horizontally.
* Meaningful categories: Data can be structured in tables and columns. New data can be added to the defined tables.
* Accept queries: SQL language is supported
* Consulted and filled: Consulted is easy. Queries and joins can be implemented. Filled is easy when tables and columns are defined. ACID integrity is supported.

**NoSQL: **

Data grow:
* Large volumes of structured, semi-structured, and unstructured data
* Flexible data model --> Can grow horizontally and vertically
* Meaningful categories. All the needed categories can be added to the documents at any moment.
* Accept queries: Documents can be consumed by complex queries. JOINS are not supported.
* Consulted and filled: Consumption is complex because of the complex queries. Filled is easy and new categories can be added to all documents. 

## DB requirements analysis

1. The DB must be able to grow during the duration of the project.
* The DB has to be able to incorporate these new categories.
* Expected entries: First year: 500 entries in the DB. Second year: 1000 entries in the DB. Third year: 2000 entries in the DB.
* Thus, the DB must be able to grow horizontally (new categories) and vertically (new entries). 

2. The DB must include meaningful categories covering the needs of the project (need of defining a metadata format accordingly)
* Initial categories identified:
 - ID
 - Name of the project
 - Project Topic
 - Type of project (open project, teaching, dissemination…) → more than one type per project
 - Website link → necessary for extracting web analytics by the partners who will do the network analysis and web parsing (RIAS, from Germany, WP3). 
 - Language
 - Categories that facilitate the gathering of demographic information (e.g. geographical location).
 - Activity/ies
* It would be helpful to search for existing categories used in DBs of similar projects. 
* It would be necessary to search for existing taxonomies in order to define the possible items for some of the categories (e.g. type of activity).

3. The DB must be able to accept queries covering the different needs of consultation of the DB. The specification/exploration of the required queries may inform (discover the need of) the creation of new categories in the DB.

4. The DB must be consulted and filled.
