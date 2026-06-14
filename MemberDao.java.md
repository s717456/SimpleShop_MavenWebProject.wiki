這是一個 **DAO（Data Access Object）介面**，主要功能是**定義 Member 資料庫操作的方法**，真正的實作會由 `MemberDaoImpl` 完成。

---

# 程式碼

```java
package backEnd.dao;

import backEnd.entity.Member;

import java.util.List;
import java.util.Optional;

public interface MemberDao {
    Member save(Member member);
    Member update(Member member);
    Optional<Member> findById(Long id);
    Optional<Member> findByUsername(String username);
    List<Member> findAll();
    void delete(Long id);
    boolean existsByUsername(String username);
}
```

---

# 1. package

```java
package backEnd.dao;
```

表示這個類別放在

```
backEnd
 ├── dao
 │     └── MemberDao.java
```

裡面。

DAO(Data Access Object) 專門負責資料庫存取。

---

# 2. import

```java
import backEnd.entity.Member;
```

引入 Member Entity。

代表這個 DAO 操作的是 Member 資料。

例如：

```
member
---------------------------
id
name
username
password_hash
email
address
phone
role
status
created_at
updated_at
```

都會對應到 Member.java。

---

```java
import java.util.List;
```

List 是 Java 集合。

可以一次存放很多 Member。

例如：

```
[
 Member1,
 Member2,
 Member3
]
```

---

```java
import java.util.Optional;
```

Optional 是 Java 8 加入的容器。

目的：

避免查不到資料時直接回傳 null。

例如：

```
Optional<Member>
```

可能是

```
有資料
```

或

```
沒有資料(empty)
```

使用時：

```java
Optional<Member> member = dao.findById(1L);

if(member.isPresent()){
    System.out.println(member.get().getName());
}
```

---

# 3. interface

```java
public interface MemberDao
```

interface（介面）

只有定義方法，

沒有真正程式內容。

例如：

```
MemberDao
│
├── save()
├── update()
├── findById()
├── findAll()
```

真正內容由

```
MemberDaoImpl implements MemberDao
```

去完成。

例如：

```java
public class MemberDaoImpl implements MemberDao {

    @Override
    public Member save(Member member){
        ...
    }

}
```

---

# 4. save()

```java
Member save(Member member);
```

功能：

新增會員。

傳入：

```
Member物件
```

例如：

```java
Member member = new Member();
member.setName("Tom");
member.setUsername("tom123");

dao.save(member);
```

資料庫：

```
INSERT INTO member(...)
VALUES(...)
```

回傳：

```
新增完成的 Member
```

通常會包含資料庫產生的 id。

```
id = 5
name = Tom
```

---

# 5. update()

```java
Member update(Member member);
```

功能：

修改會員資料。

例如：

```
原本：

Tom
電話：0912xxxxxx

↓

修改：

Tom
電話：0988xxxxxx
```

SQL：

```
UPDATE member
SET phone='0988xxxxxx'
WHERE id=5;
```

回傳：

```
修改完成的 Member
```

---

# 6. findById()

```java
Optional<Member> findById(Long id);
```

功能：

利用 id 查詢會員。

例如：

```
id = 3
```

SQL：

```
SELECT *
FROM member
WHERE id=3;
```

回傳：

```
Optional<Member>
```

有資料：

```
Optional
 └── Member
```

沒有資料：

```
Optional.empty()
```

---

# 7. findByUsername()

```java
Optional<Member> findByUsername(String username);
```

功能：

利用帳號查詢會員。

例如：

```
username = "admin"
```

SQL：

```
SELECT *
FROM member
WHERE username='admin';
```

登入時最常使用。

流程：

```
使用者輸入帳號
        │
        ▼
findByUsername()
        │
        ▼
找到Member
        │
        ▼
比對密碼
```

---

# 8. findAll()

```java
List<Member> findAll();
```

功能：

查詢全部會員。

SQL：

```
SELECT *
FROM member;
```

回傳：

```
List<Member>
```

例如：

```
[
 Tom,
 Jack,
 Alice,
 Mary
]
```

通常用於：

* 後台會員管理
* 會員列表頁
* API `/api/members`

---

# 9. delete()

```java
void delete(Long id);
```

功能：

刪除會員。

傳入：

```
id = 8
```

SQL：

```
DELETE FROM member
WHERE id=8;
```

回傳：

```
void
```

表示：

沒有回傳值，只負責執行刪除。

---

# 10. existsByUsername()

```java
boolean existsByUsername(String username);
```

功能：

檢查帳號是否存在。

例如：

```
username = "admin"
```

SQL：

```
SELECT COUNT(*)
FROM member
WHERE username='admin';
```

如果：

```
有資料
```

回傳

```
true
```

如果：

```
沒有資料
```

回傳

```
false
```

最常用在註冊：

```
使用者輸入帳號
        │
        ▼
existsByUsername()
        │
        ├── true
        │      帳號已存在
        │
        └── false
               可以註冊
```

---

# 整體流程圖

```
Controller / REST API
          │
          ▼
     MemberDao
          │
 ┌────────┼─────────┐
 │        │         │
save() update() findById()
 │        │         │
findByUsername()
 │
findAll()
 │
delete()
 │
existsByUsername()
          │
          ▼
     MemberDaoImpl
          │
          ▼
      JPA / Hibernate
          │
          ▼
        MySQL
```

---

## 面試可以這樣介紹

> **MemberDao 是會員資料存取介面（DAO），遵循 DAO Pattern，將資料庫操作與商業邏輯分離。它定義了新增（save）、修改（update）、依 ID 或帳號查詢（findById、findByUsername）、查詢全部（findAll）、刪除（delete）以及檢查帳號是否存在（existsByUsername）等方法，再由 MemberDaoImpl 使用 JPA/Hibernate 實作，讓 Controller 或 Service 不需要直接接觸資料庫，提高程式的可維護性與擴充性。**
