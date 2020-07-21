__*** This is Legacy documentation *** here's the links to the current docs:__

_**Tip**: There are many unit tests in the source code that can be used as Examples of how to do things. There is also a test web project that has plenty of examples of how to configure indexes and search them._

* [Indexing](https://shazwazza.github.io/Examine/indexing)
* [Configuration](https://shazwazza.github.io/Examine/configuration)
* [Searching](https://shazwazza.github.io/Examine/searching)
* [Sorting](https://shazwazza.github.io/Examine/sorting)

---

When [performing searches with Examine](FluentSearchApi) you can also have Examine order the results on a particular field. When the sorting is done by Examine (i.e. Lucene) the processing will be much more efficient than sorting the results after the search results are returned. Further more by having the sorting performed by Lucene, effective paging can be achieved.

By default, the results are sorted by Score which is generally what you'd want. However in some cases you might want to sort on a custom field. This is easily done by using the `OrderBy` or `OrderByDescending` methods on the `ISearchCriteria` instance. For example:

```cs
var sc = ExamineManager.Instance.CreateSearchCriteria();

var query = sc.Field("myField", "myValue")
     .And()
     .OrderBy("myCustomSortField");

IEnumerable<SearchResult> results = ExamineManager.Instance.Search(     
     query.Compile(), /* prepares the query to be handled by the searcher /*
     100              /* optional max record count */); 
```

## Field types

In many cases you might need to tell Examine what type of data is stored in the field you are sorting on so it knows how to order the results. For example, if the field stores integers then sorting by string is going to return misleading results. 

Examine will be try to sort the values that are stored based on strings by default but if the field you have is not a string then the field type should be defined in config along with a flag telling Examine that this field is sortable by it's native format (this affects how it is stored in the index). For example in your index set definition you could have something like this to specify that `likes` are sortable and have a value type of `INT`:

```xml
<IndexSet SetName="documentationIndexSet" IndexPath="~/App_Data/TEMP/ExamineIndexes/documentation/">
    <IndexUserFields>
      <add Name="doc"/>
      <add Name="likes" Type="INT" EnableSorting="true"/>
    </IndexUserFields>
</IndexSet>
```

Then when you are performing a sort operation during searching you use a special syntax to tell Examine that this is a typed field:

```cs
var sc = ExamineManager.Instance.CreateSearchCriteria();

var query = sc.Field("doc", "hats")
     .And()
     .OrderBy("likes[Type=INT]");
```

The different `Type` values that can be used are (these are Lucene specific):

* SCORE
* DOC
* AUTO
* STRING (default)
* INT
* FLOAT
* LONG
* DOUBLE
* SHORT
* CUSTOM
* BYTE
* STRING_VAL

It's important to know that if you are sorting by a specific value type then in most cases you should be storing the value as that value type. 