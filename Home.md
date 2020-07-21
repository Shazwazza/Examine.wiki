__*** This is Legacy documentation *** here's the links to the current docs:__

_**Tip**: There are many unit tests in the source code that can be used as Examples of how to do things. There is also a test web project that has plenty of examples of how to configure indexes and search them._

* [Indexing](https://shazwazza.github.io/Examine/indexing)
* [Configuration](https://shazwazza.github.io/Examine/configuration)
* [Searching](https://shazwazza.github.io/Examine/searching)
* [Sorting](https://shazwazza.github.io/Examine/sorting)

---

## What is Examine?

Examine allows you to index and search data easily and wraps the Lucene.Net indexing/searching engine. Lucene is _super_ fast and allows for very fast searching even on very large amounts of data. Examine is provider based so it is very extensible and allows you to configure as many indexes as you like and each may be configured individually. Out of the box Examine gives you abstract implementations of Lucene based indexers and searchers as well as a Fluent API that can be used to search for your data.

### Documentation links
* [Terminology](wiki/Terminology)
* [Naming Conventions](wiki/NamingConventions)
* [Creating an Index Set](wiki/IndexSet)
     * Index sets are an index definition, what fields and field types are included in the index
* [Creating an Indexer](wiki/Indexer)
     * An indexer is the object that performs the indexing (writing) of values for an index set
* [Creating a Searcher](wiki/Searcher)
     * A searcher is the object that performs the searching (reading) of the values in an index set
* [ExamineManager](wiki/ExamineManager)
     * The Examine.ExamineManager is a the object which exposes all of the index and search providers which are registered in the application, it is the starting point for using the Examine APIs
* [Fluent Search API](wiki/FluentSearchApi) & [Sorting results](wiki/Sorting-results)
* [Support for faceted search](wiki/Facets)
* _For *UmbracoExamine* documentation see [http://our.umbraco.org/documentation/Reference/Searching/Examine/](http://our.umbraco.org/documentation/Reference/Searching/Examine/)_
