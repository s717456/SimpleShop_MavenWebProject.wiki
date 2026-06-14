這個 `MemberDaoImpl` 是 **DAO（Data Access Object）實作類別**，主要負責所有 **Member 資料表的 CRUD 操作**。

它實作了 `MemberDao` 介面，因此必須完成介面定義的所有方法。

```java
public class MemberDaoImpl implements MemberDao
```

---

# import 區

```java
import backEnd.dao.MemberDao;
import backEnd.entity.Member;
import backEnd.util.JpaUtil;
```

### 功能

引入自己專案的類別。

```
MemberDao      -> DAO介面
Member         -> Entity(JPA對應member資料表)
JpaUtil        -> 建立EntityManager工具類
```

---

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.EntityTransaction;
import jakarta.persistence.NoResultException;
```

### JPA 相關類別

```
EntityManager      -> 操作資料庫
EntityTransaction  -> 控制交易(begin、commit、rollback)
NoResultException  -> 查不到資料時拋出的例外
```

---

```java
import java.util.List;
import java.util.Optional;
```

```
List      -> 回傳多筆資料
Optional  -> 避免回傳 null
```

---

# save()

```java
@Override
public Member save(Member member)
```

## 功能

新增會員。

流程：

```
Member物件
     │
     ▼
persist()
     │
     ▼
INSERT INTO member ...
```

---

## 建立 EntityManager

```java
EntityManager em = JpaUtil.getEntityManager();
```

相當於：

```
EntityManager
        │
        ▼
連接資料庫
```

---

## 建立交易

```java
EntityTransaction tx = em.getTransaction();
```

取得 Transaction。

之後可以：

```
begin()
commit()
rollback()
```

---

## 開始交易

```java
tx.begin();
```

開始 Transaction。

```
BEGIN
```

---

## 新增資料

```java
em.persist(member);
```

JPA：

```
Member物件
      │
      ▼
persist()
      │
      ▼
INSERT INTO member(...)
```

---

## 提交交易

```java
tx.commit();
```

代表：

```
BEGIN

INSERT ...

COMMIT
```

真正寫入資料庫。

---

## 回傳新增物件

```java
return member;
```

通常此時：

```
member.getId()
```

已經會有自動產生的 id。

---

## 發生錯誤

```java
catch (RuntimeException e)
```

例如：

```
username重複
SQL錯誤
Constraint錯誤
```

---

### rollback

```java
if (tx.isActive()) {
    tx.rollback();
}
```

代表：

```
BEGIN

INSERT ...

失敗

ROLLBACK
```

資料完全不會寫入。

---

## finally

```java
em.close();
```

一定會執行。

避免：

```
Connection Leak
```

---

# update()

```java
public Member update(Member member)
```

用途：

更新會員資料。

---

核心：

```java
Member merged = em.merge(member);
```

merge：

```
修改前：

Member(id=1,name=Tom)

↓

修改

↓

Member(id=1,name=Jack)

↓

UPDATE member
SET name='Jack'
WHERE id=1
```

---

最後：

```
commit()

return merged;
```

---

# findById()

```java
public Optional<Member> findById(Long id)
```

查詢：

```
SELECT *
FROM member
WHERE id=?
```

---

核心：

```java
em.find(Member.class, id)
```

如果找到：

```
Member物件
```

如果沒有：

```
null
```

---

再包成：

```java
Optional.ofNullable(...)
```

結果：

```
找到：

Optional(Member)

沒找到：

Optional.empty()
```

避免直接回傳 null。

---

# findByUsername()

```java
public Optional<Member> findByUsername(String username)
```

JPQL：

```java
SELECT m
FROM Member m
WHERE m.username=:username
```

注意：

這裡不是 SQL。

是：

```
Entity：

Member

不是：

member資料表
```

---

設定參數：

```java
.setParameter("username", username)
```

等同：

```
WHERE username='tom'
```

---

取得唯一結果：

```java
getSingleResult();
```

如果：

```
找到一筆
```

回傳：

```
Member
```

---

如果：

```
沒有任何資料
```

JPA 不會回傳 null。

而是：

```
throw NoResultException
```

所以：

```java
catch (NoResultException e) {
    return Optional.empty();
}
```

最後得到：

```
找到：

Optional(Member)

找不到：

Optional.empty()
```

---

# findAll()

```java
public List<Member> findAll()
```

JPQL：

```java
SELECT m
FROM Member m
ORDER BY m.id DESC
```

代表：

```
SELECT *
FROM member
ORDER BY id DESC
```

回傳：

```
List<Member>
```

例如：

```
[
 Member(id=5),
 Member(id=4),
 Member(id=3)
]
```

---

# delete()

```java
public void delete(Long id)
```

流程：

```
id

↓

find()

↓

Member

↓

remove()

↓

DELETE
```

---

先查詢：

```java
Member member = em.find(Member.class, id);
```

---

判斷：

```java
if (member != null)
```

避免：

```
remove(null)
```

發生錯誤。

---

真正刪除：

```java
em.remove(member);
```

SQL：

```
DELETE
FROM member
WHERE id=?
```

---

最後：

```
commit()
```

完成刪除。

---

# existsByUsername()

```java
public boolean existsByUsername(String username)
```

用途：

判斷帳號是否存在。

例如：

```
註冊前先檢查：

tom 是否已存在？
```

---

JPQL：

```java
SELECT COUNT(m)
FROM Member m
WHERE m.username=:username
```

SQL：

```
SELECT COUNT(*)
FROM member
WHERE username='tom'
```

---

取得結果：

```java
Long count
```

例如：

```
username=tom

找到1筆

count=1
```

---

回傳：

```java
return count != null && count > 0;
```

結果：

```
count=0

false

-----------------

count=1

true
```

---

# 整體流程圖

```
Controller / Service
          │
          ▼
   MemberDaoImpl
          │
          ▼
 JpaUtil.getEntityManager()
          │
          ▼
    EntityManager
          │
          ├── persist()  -> INSERT
          ├── merge()    -> UPDATE
          ├── find()     -> SELECT
          ├── remove()   -> DELETE
          └── JPQL       -> 查詢
          │
          ▼
       MySQL Database
```

## 面試可以一句話總結

> `MemberDaoImpl` 是 DAO 層的 JPA 實作類別，透過 `EntityManager` 操作資料庫，負責 Member 的新增（persist）、修改（merge）、查詢（find、JPQL）、刪除（remove），並利用 `EntityTransaction` 管理交易、`Optional` 處理可能不存在的查詢結果，使程式具有良好的封裝性與例外處理能力。
