Much of the functionality of nias3-engine has been superseded by n3-transport. This documents the write and read models of nias3-engine, which are a dependency for the nias3 front end.

Nias3-engine is set up to pass its tuples to three read models:

* a Hexastore, which is a key/value store (boltDB) where a tuple is stored with all permutations of its SPO as keys, and which allows retrieval on key prefixes. 
  * The context of a tuple is prefixed to all keys, and the key is of format `c:"..." s:"..." p:"..." o:"...."`, with the contents of each of c s p o is quote-escaped, to avoid ambiguity.
  * The variant Hexastore key ordering is used by nias3, e.g. to request tuples by just XPath prefix, regardless of their subject.
  * The hexastore allows flexible low-level queries on tuples, but queries on each of S P O are just as possible in Influx, so it is not a given that we will need to implement a hexastore in n3-transport.
  * The hexastore stores only the latest version of a tuple under its respective keys, and tombstones previous versions of the tuple under a different key. (A tuple is considered changed if it has the same C S P but different O. Empty O is used to indicate tuple deletion.)

* Influx, which is a time-series database, with each version of each tuple stored sequentially. Queries to influx will by default need to retrieve the most recent instance of a tuple with the given C S P.
* Mongo, which stores each object (corresponding to a set of tuples with the same subject) as a separate document; the object is represented in Mongo as JSON, treating the predicates as JSON Paths.

nias3-engine applies versioning to all tuples it ingests. 