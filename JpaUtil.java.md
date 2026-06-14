這個 `JpaUtil.java` 是 **JPA 工具類別（Utility Class）**，主要用途是**統一管理 EntityManagerFactory 和建立 EntityManager**。

下面逐行說明。

---

# 完整程式碼

```java
package backEnd.util;

import jakarta.persistence.EntityManager;
import jakarta.persistence.EntityManagerFactory;
import jakarta.persistence.Persistence;

public final class JpaUtil {

    private static final EntityManagerFactory EMF = Persistence.createEntityManagerFactory("simpleShopPU");

    private JpaUtil() {
    }

    public static EntityManager getEntityManager() {
        return EMF.createEntityManager();
    }

    public static void close() {
        if (EMF.isOpen()) {
            EMF.close();
        }
    }
}
```

---

# 第一部分：package

```java
package backEnd.util;
```

代表這個類別放在

```
backEnd
 └── util
      └── JpaUtil.java
```

通常 `util` 放的是工具類別，例如：

```
JpaUtil.java
PasswordUtil.java
DateUtil.java
JsonUtil.java
```

---

# 第二部分：import

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.EntityManagerFactory;
import jakarta.persistence.Persistence;
```

引入 JPA 的三個重要類別。

---

## EntityManager

```java
EntityManager
```

可以把它想成：

> **和資料庫溝通的物件。**

例如：

```
EntityManager
       │
       ├── persist()
       ├── merge()
       ├── remove()
       ├── find()
       └── createQuery()
```

像這樣：

```java
EntityManager em = JpaUtil.getEntityManager();

Member member = em.find(Member.class, 1L);
```

---

## EntityManagerFactory

```java
EntityManagerFactory
```

可以理解成：

> **EntityManager 的工廠。**

它負責建立很多個 EntityManager。

```
EntityManagerFactory
          │
          ├──── EntityManager1
          ├──── EntityManager2
          ├──── EntityManager3
          └──── EntityManager4
```

---

## Persistence

```java
Persistence
```

作用：

> 根據 `persistence.xml` 建立 EntityManagerFactory。

例如：

```
Persistence
      │
      ▼
讀取 persistence.xml
      │
建立 EntityManagerFactory
```

---

# 第三部分：final class

```java
public final class JpaUtil
```

`final` 表示：

```
JpaUtil
   ↑
不能被 extends
```

例如：

```
class Test extends JpaUtil
```

會直接編譯錯誤。

---

## 為什麼？

因為它只是工具類別，不需要被繼承。

---

# 第四部分：EMF

```java
private static final EntityManagerFactory EMF =
    Persistence.createEntityManagerFactory("simpleShopPU");
```

這一行非常重要。

---

## 它做什麼？

建立整個專案唯一的一個 EntityManagerFactory。

```
專案啟動
      │
      ▼
建立 EntityManagerFactory
      │
存在 static 變數 EMF
      │
之後所有 DAO 共用
```

---

## simpleShopPU 是什麼？

就是 `persistence.xml` 裡面的：

```xml
<persistence-unit name="simpleShopPU">
```

例如：

```xml
<persistence version="3.1">

    <persistence-unit name="simpleShopPU">

        ...

    </persistence-unit>

</persistence>
```

所以：

```
Persistence.createEntityManagerFactory("simpleShopPU")
```

就是：

> 「請建立名稱叫做 simpleShopPU 的 Persistence Unit。」

---

# 為什麼是 static？

```java
private static final EntityManagerFactory EMF
```

代表：

整個 JVM 只有一個。

```
JVM
 │
 └──── EMF
        │
        ├── DAO1 使用
        ├── DAO2 使用
        ├── DAO3 使用
        └── DAO4 使用
```

---

## 為什麼不要一直 new？

因為：

```
EntityManagerFactory
```

建立成本非常高。

它會：

```
讀 persistence.xml
↓
建立連線池
↓
掃描 Entity
↓
初始化 Hibernate
↓
建立 Metadata
```

如果每次 CRUD 都建立：

```
save()
 ↓
createEntityManagerFactory()

update()
 ↓
createEntityManagerFactory()

find()
 ↓
createEntityManagerFactory()
```

效率會非常差。

所以官方建議：

> 一個應用程式只建立一個 EntityManagerFactory。

---

# 第五部分：private 建構子

```java
private JpaUtil() {
}
```

表示：

不能建立物件。

例如：

```
JpaUtil util = new JpaUtil();
```

會編譯失敗。

---

## 為什麼？

因為它只有 static 方法。

所以直接：

```
JpaUtil.getEntityManager();
```

而不是：

```
JpaUtil util = new JpaUtil();
util.getEntityManager();
```

---

# 第六部分：getEntityManager()

```java
public static EntityManager getEntityManager() {
    return EMF.createEntityManager();
}
```

作用：

每次呼叫都建立一個新的 EntityManager。

例如：

```
DAO
 │
 ▼
JpaUtil.getEntityManager()
 │
 ▼
EMF.createEntityManager()
 │
 ▼
回傳新的 EntityManager
```

---

例如：

```java
EntityManager em = JpaUtil.getEntityManager();

Member member = em.find(Member.class, 1L);

em.close();
```

流程：

```
EMF
 │
 ├──── createEntityManager()
 │
 ▼
EntityManager
 │
 ▼
CRUD
 │
 ▼
close()
```

---

# 第七部分：close()

```java
public static void close() {
    if (EMF.isOpen()) {
        EMF.close();
    }
}
```

用途：

關閉整個 EntityManagerFactory。

---

## isOpen()

```java
if (EMF.isOpen())
```

先確認：

```
EMF 是否還開著？
```

如果：

```
true
```

就：

```
EMF.close();
```

---

## 為什麼需要 close？

程式結束時：

```
JVM
 │
 ▼
EMF.close()
 │
 ▼
釋放：

✓ Database Connection
✓ Cache
✓ Thread
✓ Resource
```

避免資源洩漏。

---

# 在 DAO 中的實際流程

例如：

```java
EntityManager em = JpaUtil.getEntityManager();

try {

    tx.begin();

    em.persist(member);

    tx.commit();

} finally {

    em.close();

}
```

流程圖：

```
JpaUtil
    │
    ▼
EntityManagerFactory (唯一一個)
    │
    ▼
createEntityManager()
    │
    ▼
EntityManager
    │
    ├── begin()
    ├── persist()
    ├── commit()
    └── close()
```

---

# 面試可以這樣回答

> `JpaUtil` 是一個 JPA 工具類別，採用工具類（Utility Class）設計。它使用 `static final EntityManagerFactory` 在應用程式啟動時建立唯一的 `EntityManagerFactory`，避免重複建立造成效能浪費；並提供 `getEntityManager()` 統一產生 `EntityManager`，供 DAO 執行 CRUD 操作。最後透過 `close()` 在應用程式結束時釋放資源，是 JPA 專案中常見且標準的管理方式。
