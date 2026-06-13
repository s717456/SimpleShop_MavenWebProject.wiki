這個 `OrderItem.java` 是 **JPA Entity（資料庫實體類別）**，代表資料庫中的 **order_item（訂單明細）** 資料表。

通常一張訂單 (`Orders`) 可以有很多個商品，因此需要 `OrderItem` 來記錄每一筆商品。

---

# 1. package

```java
package backEnd.entity;
```

表示這個類別放在

```
backEnd
 └── entity
      └── OrderItem.java
```

通常 entity 都是對應資料庫 Table。

---

# 2. import

```java
import jakarta.persistence.*;
```

引入 JPA 的 Annotation。

例如

```
@Entity
@Table
@Id
@ManyToOne
@Column
```

都是 JPA 提供的功能。

---

# 3. Entity

```java
@Entity
@Table(name = "order_item")
public class OrderItem {
```

代表

```
Java Class
      ↓
OrderItem
      ↓
資料庫
order_item Table
```

如果沒有指定

```
@Table(name="order_item")
```

JPA 會預設使用類別名稱。

---

# 4. 主鍵 id

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

意思：

```
order_item

+----+------------+
| id | AUTO_INCREMENT |
+----+------------+
```

例如

```
id
1
2
3
4
```

都是資料庫自己產生。

---

# 5. Orders 關聯

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "order_id", nullable = false)
@JsonbTransient
private Orders order;
```

## 意思

很多 OrderItem

↓

屬於同一張 Orders。

```
Orders
---------
id = 1001

↓

OrderItem
---------
id=1
id=2
id=3
```

所以是

```
Many OrderItem
        ↓
      One Orders
```

---

## JoinColumn

```
@JoinColumn(name="order_id")
```

代表資料表：

```
order_item

id
order_id
product_id
quantity
```

其中

```
order_id
```

就是外鍵。

例如

```
order_item

id   order_id
1    1001
2    1001
3    1002
```

---

## FetchType.LAZY

```
@ManyToOne(fetch = FetchType.LAZY)
```

意思：

先不要查 Orders。

只有真的需要：

```
orderItem.getOrder()
```

才去 SQL 查詢。

例如：

```
SELECT * FROM order_item;

```

只會查：

```
id
product_id
quantity
...
```

而不是：

```
SELECT
order_item...
JOIN orders...
```

可以提高效能。

---

## JsonbTransient

```
@JsonbTransient
```

表示：

轉 JSON 時忽略這個欄位。

例如：

沒有它：

```
Order
 └── OrderItem
       └── Order
            └── OrderItem
                  └── Order
```

會一直循環。

最後可能：

```
StackOverflowError
```

所以加：

```
@JsonbTransient
```

就不會輸出 order。

---

# 6. Product 關聯

```java
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "product_id", nullable = false)
private Product product;
```

代表：

```
很多 OrderItem
        ↓
      一個 Product
```

例如

```
Product

id=10
Apple

↓

OrderItem1
OrderItem2
OrderItem3
```

都可以引用同一個商品。

---

## EAGER

```
fetch = FetchType.EAGER
```

意思：

查 OrderItem 時：

```
SELECT order_item...

```

JPA 會順便查 Product。

因此：

```
OrderItem
 ├── quantity
 ├── price
 └── Product(name,price...)
```

直接就有 Product 可用。

---

# 7. quantity

```java
@Column(nullable = false)
private Integer quantity;
```

代表購買數量。

例如

```
quantity = 3
```

表示買三個。

資料庫：

```
quantity INT NOT NULL
```

---

# 8. price

```java
@Column(nullable = false,
precision = 10,
scale = 2)
private BigDecimal price;
```

代表單價。

例如：

```
299.99
```

使用：

```
BigDecimal
```

而不是：

```
double
float
```

因為金額不能有浮點誤差。

---

## precision 與 scale

```
precision = 10
scale = 2
```

表示：

最多

```
99999999.99
```

共 10 位數，小數 2 位。

SQL：

```
DECIMAL(10,2)
```

---

# 9. subtotal

```java
@Column(nullable = false,
precision = 10,
scale = 2)
private BigDecimal subtotal;
```

代表：

```
小計

price × quantity
```

例如：

```
price = 100

quantity = 3

subtotal = 300
```

---

# 10. createdAt

```java
@Column(name = "created_at")
private LocalDateTime createdAt;
```

對應：

```
created_at
```

資料庫欄位。

例如：

```
2026-06-13 21:15:30
```

---

# 11. Constructor

空建構子：

```java
public OrderItem() {
}
```

JPA 規定 Entity 必須提供。

Hibernate 建立物件時會使用。

---

另一個建構子：

```java
public OrderItem(
    Product product,
    Integer quantity,
    BigDecimal price,
    BigDecimal subtotal)
```

方便建立：

```java
OrderItem item =
    new OrderItem(product,
                  2,
                  new BigDecimal("300"),
                  new BigDecimal("600"));
```

不用一直呼叫 setter。

---

# 12. @PrePersist

```java
@PrePersist
public void prePersist() {
    createdAt = LocalDateTime.now();
}
```

JPA 在第一次存入資料庫前自動執行。

例如：

```
entityManager.persist(orderItem);
```

會自動：

```
createdAt = LocalDateTime.now();
```

所以不用手動設定。

---

# 13. Getter / Setter

例如：

```java
public BigDecimal getSubtotal() {
    return subtotal;
}

public void setSubtotal(BigDecimal subtotal) {
    this.subtotal = subtotal;
}
```

作用：

```
Controller
        ↓
Service
        ↓
DAO
        ↓
Entity
```

可以讀取與修改欄位。

例如：

```java
item.setQuantity(5);

BigDecimal total = item.getSubtotal();
```

---

# 整體關聯圖（面試很好用）

```
Orders (一張訂單)
+----------------+
| id             |
| member_id      |
| total_amount   |
+----------------+
        |
        | 1
        |
        |-------------------------
        |                         |
        |                         |
        n                         n
+----------------+      +----------------+
|   OrderItem    |      |   OrderItem    |
+----------------+      +----------------+
| id             |      | id             |
| order_id  FK   |      | order_id  FK   |
| product_id FK  |      | product_id FK  |
| quantity       |      | quantity       |
| price          |      | price          |
| subtotal       |      | subtotal       |
+----------------+      +----------------+
        |
        | n
        |
        | 1
+----------------+
|    Product     |
+----------------+
| id             |
| name           |
| price          |
+----------------+
```

簡單來說，`OrderItem` 就是**訂單明細實體**，負責連接 **Orders（訂單）** 與 **Product（商品）**，並記錄每個商品的**數量、單價、小計與建立時間**，是購物網站 MVC + JPA 專案中非常核心的資料模型。
