The simplest way to query the data is using the primary key. However, in most cases, it is not true. Therefore Gemlite introduce a secondary indexing mechanism.<BR>
* Similar to SQL syntax
* High performance
* Integration in Gemlite-shell, various commands like create list drop …
* Concise API calls

## Syntax of Secondary Index

Create Index <IndexName>[:orderNumber] on <RegionName> using <Field1,Field2,...>|<UDF(Filed1,Field2,...)> order by <Field1,Field2,...>|<CompUDF(Filed1,Field2,...)><br>


<> means compulsory value and [] means optional value. UDF means user define function and CompUDF means compare user define function. The default value of orderNumber is 0.
