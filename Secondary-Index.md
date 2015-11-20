The simplest way to query the data is using the primary key. However, in most cases, it is not true. Therefore Gemlite introduce a secondary indexing mechanism.<BR>
* Similar to SQL syntax
* High performance
* Integration in Gemlite-shell, various commands like create list drop …
* Concise API calls

## Syntax of Secondary Index

Create Index <IndexName>[:orderNumber] on <RegionName> using <Field1,Field2,...>|<UDF(Filed1,Field2,...)> order by <Field1,Field2,...>|<CompUDF(Filed1,Field2,...)><br>
<> means compulsory value and [] means optional value. UDF means user define function and CompUDF means compare user define function. The default value of orderNumber is 0.

Create HashIndex <HashIndexName> on <RegionName> from <Field1,Field2,...> to <Field1,Field2,...><br>
<> means compulsory value and [] means optional value. <br>
Note that HashIndex is an advanced feature. You will know the detailed information during the following courses.

## Use Gemlite-shell to create secondary index : 
`g>create index --clause "Create Index CustomerIndex01 on customer using name order by name"`<br>
`Index Definition:Create Index CustomerIndex01 on customer using name order by name`<br>
`MemberID: liufeng<v2>:23231 IP: 127.0.0.1 Port: 60673 create successfully`<br>
`MemberID: liufeng<v1>:4197 IP: 127.0.0.1 Port: 60669 create successfully`<br>

## How to use Secondary Index
In the previous courses , we learn how to create secondary index , then we will learn how to use secondary index to speedup logic query.

Define Remote Service
* Extends class gemlite.core.api.logic.AbstractRemoteService
* Specify @RemoteService annotation
* implement the inherited abstract method IRemoteService. doExecute()
`@RemoteService(name = "QueryByCustomerName")`<br>
`public class QueryByCustomerName extends AbstractRemoteService<List<Customer>>`<br>
`{`<br>
  `public List<Customer> doExecute(Object userArgs, Set<Object> filters)`<br>
  `{`<br>
`IndexClause idx = LogicServices.newIndexClause("CustomerIndex01");`<br>
`Set<CustomerKey> customerKeySet = idx.column("name", “Mike”).query(CustomerKey.class);`<br>
      `…`<br>