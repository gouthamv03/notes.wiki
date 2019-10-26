## Data models

| Relational                    | Document                          |
| ----------------------------- | --------------------------------- |
| Schema on write                   | Schema on read                    |
| Relational db has a primary data row which references other tables. Eg. LinkedIn profile will point to a separate table for Location using an id, separate table for recommendations etc. each with a primary key id that points to the original row. First one helps keep an abstraction where Location data can change in a global way for everyone pointing to it. Second one helps organize multiple data points under a separate table rather than keep it with the primary table. Models exist where data can be inserted as a blob in the primary table but searching, indexing is usually hard in these  | Document model represents data as a blob, in json, xml or other formats. All data is usually nested within the original blob. References can be made to other document collections with an id, but combining these is a job for the application    |
| Not straightforward to use in code    | Relatively straightforward to use in code     |
| Complex joins handled in db           | Application handles joins     |
| Relational db can split it into smaller units and keep data contiguous with special features    | Whole object is stored contiguously and loaded fully always. For very large documents, pulling the whole file for a small update is wasteful. So it makes sense to keep smaller docs where needed   |
| Declarative queries and languages - makes it easier, db can optimize, query stays the same     | Imperative querying - which is specific code on client side     |
| Declarative queries can be parallelized | Imperative queries are running on one core usually in series   |

Distinction of Declarative vs Imperative apply to the UI world as well. Eg. CSS styling (declarative) lets browser handle styling, Javascript (imperative) can do the same thing, but it handles the style in more complicated code. Leaving styling to the browser as with CSS is easier to do and lets the browser drive workflow and optimizations.

Graph DB - when many-to-many relationships are one too many. Data modeled this way usually also has applications that use popular graph algorithms to find solutions. Graph is made of vertices and edges. These vertices can be of any type making the graph db super-flexible. Triple-stores do the same thing with (subject, predicate, object). Several query languages to make declarative queries on graph DBs.

Overall each data model has its own use-cases and applications.