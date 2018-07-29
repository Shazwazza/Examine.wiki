There's 3 'Grouped' methods: `GroupedAnd`, `GroupedOr`, `GroupedNot`. Each of these methods produces slightly different output due to the way boolean logic works.

Each of these methods accepts 2 collections: `IEnumerable<string> fields`, `IEnumerable<string> vals`

## GroupedAnd

##### Single field + single val, example:

`criteria.GroupedAnd(new[] { "id" }.ToList(), new[] { "1" });`

outputs:

> +(+id:1)

That one is pretty straight forward

##### Multi field + single val, example:

`criteria.GroupedAnd(new[] { "id", "parentID" }.ToList(), new[] { "1" });`

outputs:

> +(+id:1 +parentID:1)

Cool, that makes sense

##### Single field + multiple vals, example:

`criteria.GroupedAnd(new[] { "id" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> +(+id:1)

Huh? You will have noticed that it ignores the multiple values, that's because a field contain match all of those values, for example "id" cannot equal "1", "2" and "3" at the same time (that is what 'Or' is for)

##### Multi field + equivalent number of vals, example:

`criteria.GroupedAnd(new[] { "id", "parentID" }.ToList(), new[] { "1", "2" });`

outputs:

> +(+id:1 +parentID:2)

Yup, i see what you did there

##### Multi field + different number of vals, example:

`criteria.GroupedAnd(new[] { "id", "parentID" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> +(+id:1 +parentID:2)

Hrm, equals the same as before. That's because of the same reason as the single field with multiple values, a field cannot equal 2 things at the same time.

## GroupedOr

##### Single field + single val, example:

`criteria.GroupedOr(new[] { "id" }.ToList(), new[] { "1" });`

outputs:

> +(id:1)

That one is pretty straight forward

##### Multi field + single val, example:

`criteria.GroupedOr(new[] { "id", "parentID" }.ToList(), new[] { "1" });`

outputs:

> +(id:1 parentID:1)

Cool, that makes sense

##### Single field + multiple vals, example:

`criteria.GroupedOr(new[] { "id" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> +(id:1 id:2 id:3)

Right, so that is different from the GroupedAnd result, and it makes sense since this searching for results where Id is *either* 1, 2 or 3.

##### Multi field + equivalent number of vals, example:

`criteria.GroupedOr(new[] { "id", "parentID" }.ToList(), new[] { "1", "2" });`

outputs:

> +(id:1 id:2 parentID:1 parentID:2)

Ahh yes, it's again different from GroupedAnd because we're matching with 'Or', so where 'id' or 'parentID' equals 1 or 2.

##### Multi field + different number of vals, example:

`criteria.GroupedOr(new[] { "id", "parentID" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> > +(id:1 id:2 id:3 parentID:1 parentID:2 parentID:3)

Right, just like the previous one, makes sense

## GroupedNot

GroupedNot is an interesting one and it's very important to know that you cannot have a 'Not' query without a previous query. For example, you cannot just do:

-id:1

Since that would force Lucene to lookup every single record and then reduce it (you can force this but it's not supported in the fluent api). You need a query like:

+name:hello -name:world

which would match all names with hello and then reduce them to ensure there's not a 'world' in the name. 

##### Single field + single val, example:

`criteria.GroupedNot(new[] { "id" }.ToList(), new[] { "1" });`

outputs:

> (-id:1)

That one is pretty straight forward but note the lack of the "+" before the braces which was there in both the GroupedAnd and the GroupedOr. That's because it doesn't really make sense, a 'Not' is more of a filter.

##### Multi field + single val, example:

`criteria.GroupedNot(new[] { "id", "parentID" }.ToList(), new[] { "1" });`

outputs:

> (-id:1 -parentID:1)

Cool, that makes sense

##### Single field + multiple vals, example:

`criteria.GroupedNot(new[] { "id" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> (-id:1 -id:2 -id:3)

Cool, that makes sense

##### Multi field + equivalent number of vals, example:

`criteria.GroupedNot(new[] { "id", "parentID" }.ToList(), new[] { "1", "2" });`

outputs:

> (-id:1 -id:2 -parentID:1 -parentID:2)

Very similar to the 'Or', it is just filtering out anything that has id or parentID equal to 1 or 2.

##### Multi field + different number of vals, example:

`criteria.GroupedNot(new[] { "id", "parentID" }.ToList(), new[] { "1", "2", "3" });`

outputs:

> > (-id:1 -id:2 -id:3 -parentID:1 -parentID:2 -parentID:3)

Yup, basically the same as 'Or'