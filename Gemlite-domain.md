## Single primary key<br>
`@Region("product")`<br> 
`@Table("product")` <br>
`@AutoSerialize`<br>
`public class Product`<br>
`{`<br>
  `@Key`<br>
  `private Integer product_id;`<br>
  `private String name;`<br>
  `private Double price;`<br>
  `...`<br>

## Composite primary key<br>
`@Region("customer")`<br>
`@Table("customer")`<br>
`@Key(CustomerKey.class)`<br>
`@AutoSerialize`<br>
`public class Customer {`<br>
<br>
`private String  name;`<br>
`private String  id_num;`<br>
`private String  telephone; `<br>
 `...`<br>
`@AutoSerialize`<br>
`public class CustomerKey`<br>
`{  `<br>
  `private String name;`<br>
  `private String id_num;`<br>
  `…`<br>
