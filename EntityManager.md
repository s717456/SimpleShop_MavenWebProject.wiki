這一行：

```java
EntityManager em = JpaUtil.getEntityManager();
```

可以拆成三個部分來理解。

---

## 1. EntityManager 是什麼？

`EntityManager` 是 **JPA（Java Persistence API）** 提供的核心物件。

它的作用就是：

> **負責操作資料庫中的 Entity（實體類別）**

例如：

```java
Member member = new Member();
member.setName("Tom");

em.persist(member);   // 新增
```

或

```java
Member member = em.find(Member.class, 1L); // 查詢
```

可以把它想像成：

```
Java程式
     │
     │
EntityManager
     │
     │
 MySQL Database
```

它就是 Java 與資料庫之間的橋樑。

---

## 2. em 是什麼？

```java
EntityManager em
```

只是宣告一個變數名稱叫做 `em`。

相當於：

```java
EntityManager entityManager = JpaUtil.getEntityManager();
```

只是大家習慣簡寫成：

```java
em
```

所以之後就可以：

```java
em.persist(member);
em.find(...);
em.remove(...);
em.merge(...);
```

---

## 3. JpaUtil.getEntityManager() 是什麼？

通常我們會自己寫一個工具類：

```java
public class JpaUtil {

    private static final EntityManagerFactory emf =
            Persistence.createEntityManagerFactory("simpleShopPU");

    public static EntityManager getEntityManager() {
        return emf.createEntityManager();
    }
}
```

### 執行流程

```
JpaUtil
    │
    │ getEntityManager()
    ▼
EntityManagerFactory
    │
    │ createEntityManager()
    ▼
EntityManager
```

所以：

```java
EntityManager em = JpaUtil.getEntityManager();
```

實際上等於：

```java
EntityManager em = emf.createEntityManager();
```

只是把建立 EntityManager 的細節包裝起來。

---

## 為什麼要用 JpaUtil？

如果每次都自己建立：

```java
EntityManagerFactory emf =
    Persistence.createEntityManagerFactory("simpleShopPU");

EntityManager em = emf.createEntityManager();
```

會有問題：

* EntityManagerFactory 建立成本很高
* 每次建立都很浪費資源
* 程式碼會一直重複

因此會寫成：

```java
JpaUtil.getEntityManager();
```

好處：

* ✅ 統一管理
* ✅ 程式碼簡潔
* ✅ EntityManagerFactory 只建立一次
* ✅ DAO 不需要知道建立流程

---

## 在 DAO 中的完整流程

例如：

```java
public Member save(Member member) {

    EntityManager em = JpaUtil.getEntityManager();
    EntityTransaction tx = em.getTransaction();

    try {
        tx.begin();

        em.persist(member);

        tx.commit();

        return member;

    } finally {
        em.close();
    }
}
```

流程圖：

```
save()
   │
   ▼
JpaUtil.getEntityManager()
   │
   ▼
取得 EntityManager (em)
   │
   ▼
開始交易 tx.begin()
   │
   ▼
em.persist(member)
   │
   ▼
SQL:
INSERT INTO member (...)
VALUES (...)
   │
   ▼
tx.commit()
   │
   ▼
em.close()
```

---

## 一句話理解

```java
EntityManager em = JpaUtil.getEntityManager();
```

意思就是：

> **透過 `JpaUtil` 建立並取得一個 `EntityManager` 物件，存放在變數 `em` 中，之後可以利用 `em` 來執行新增（persist）、查詢（find）、修改（merge）、刪除（remove）等所有 JPA 資料庫操作。**
