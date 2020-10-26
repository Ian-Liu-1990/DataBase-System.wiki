## １.資料操縱語言（Data Manipulation Language, DML）
* 定義 : 是用於資料庫操作，對資料庫**其中的物件和資料**執行**存取工作的**編程語句，
* 實現 : 以**INSERT、UPDATE、DELETE三種指令為核心，分別代表插入(意指新增或建立)、更新(修改)與刪除(銷毀)**。而**加上 SQL的SELECT語句**，歐美地區的開發人員把這四種指令，**以「CRUD」(分別為 Create, Retrieve, Update, Delete)來稱呼；以四個漢字：增 查 改 刪 來略稱**。

----------------------------------
## ２. [內部合併]()查詢步驟
### 多個資料表的查詢
* **定義** : 當需要查詢的資料跨越數個資料表，再經過合併成一個[**虛擬資料表(View)**]()

## 合併步驟
### 1. 找出需要的Table，[結果等同於CROSS JOIN]()
```sql
SELECT *
FROM T1, T2, T3;
```

### 2. 進行合併(以內部合併為例)
```sql
SELECT *
FROM T1, T2, T3;
WHERE (T1 與 T2 關聯) AND
      (T2 與 T3 關聯)
```
[**或**]()

```sql
SELECT *
FROM T1 
     INNER JOIN T2 ON T1.欄位 = T2.欄位 // 按照關聯順序(T1 與 T2 關聯)
     INNER JOIN T3 ON T2.欄位 = T3.欄位 // 按照關聯順序(T2 與 T3 關聯)
     INNER JOIN T4 ON T3.欄位 = T4.欄位 // 按照關聯順序(T3 與 T4 關聯)  "順序不要亂"
```

### 3. 加入篩選條件
```sql
SELECT *
FROM T1, T2, T3;
WHERE(  (T1 與 T2 關聯) AND
        (T2 與 T3 關聯)     ) AND (條件1 AND 條件 2)
```

### 4. 填入[要輸出的資料]()
```sql
SELECT 資料欄位1, 資料欄位2, 資料欄位3, ...
FROM T1, T2, T3;
WHERE(  (T1 與 T2 關聯) AND
        (T2 與 T3 關聯)     ) AND (條件1 AND 條件 2)
```

### 5. [**分群分組**]()與[***聚集函數***]()
```sql
SELECT 資料欄位1, 資料欄位2, 資料欄位3, "聚集函數1", "聚集函數2"
FROM T1, T2, T3;
WHERE(  (T1 與 T2 關聯) AND
        (T2 與 T3 關聯)     ) AND (條件1 AND 條件 2)
GROUP BY 資料行1, 資料行2
```

### 6. [**聚集函數**]()[***"後的"的結果篩選***]()
```sql
SELECT 資料欄位1, 資料欄位2, 資料欄位3, "聚集函數1", "聚集函數2"
FROM T1, T2, T3;
WHERE(  (T1 與 T2 關聯) AND
        (T2 與 T3 關聯)     ) AND (條件1 AND 條件 2)
GROUP BY 資料行1,  資料行2
HAVING 針對聚集函數結果的條件篩選
```

### 7. 對[最終結果進行排序]()
```sql
SELECT 資料欄位1, 資料欄位2, 資料欄位3, "聚集函數1", "聚集函數2"
FROM T1, T2, T3;
WHERE(  (T1 與 T2 關聯) AND
        (T2 與 T3 關聯)     ) AND (條件1 AND 條件 2)
ORDER BY 資料行1,  資料行2
HAVING 針對聚集函數結果的條件篩選
ORDER BY 資料行1 [ASC/DESC], /DESC], "聚集函數1" [ASC/DESC]
```

### 8. 其他(再加入其他不同需求)，[子查詢]()
* [第一個搜尋結果的集合，**是否存在另一個子查詢的結果內where, IN，NOT IN會時常用到**]()

```sql
SELECT 資料欄位1, 資料欄位2, 資料欄位3, "聚集函數1", "聚集函數2"
FROM T1, T2, T3;
WHERE 欄位條件 IN ( // 子集合
       SELECT 資料欄位1, 資料欄位2, 資料欄位3, "聚集函數1", "聚集函數2"
       FROM T1, T2, T3;
)
```
------------------------------
## ３. [**６個外部合併**](https://mazhuang.org/2017/09/11/joins-in-sql/)
* **定義** : 兩個資料表之間的關聯，[以其中一個資料表為主要的輸出，**主要表內所有資料皆會輸出**，~對應不到~另一資料表的資料行，***將填入Null Value***]()

|PK | value |  
|:--:|:----:|   
|1|Both a b|
|2|Only|

| PK | value |
|:--:|:----:|
|1|Both a b|
|3| Only b|
### Inner Join
* [**屬於內部連接**]()

### １. [LEFT JOIN或LEFT OUTER JOIN]()

* **定義** : [返回**左表全部列**，並且對應右表，~沒對應到右表的~***左表列顯示為Null***]()

* **目的** : [幫助找對~沒有對應的列~(**沒有銷售產品，沒有客戶，沒有產出等等**)]()

* **範例**: 查詢每一位員工所承接的訂單資料，即使沒有承接訂單的員工也要列出，並依據員工編號遞增排序

| 表單 | 說明 |
|:----:|:-----:|
|主要關聯|**每一位員工**，且[~沒有承接訂單~(Null表示)的**員工也要列出**]()|
|次要關聯|反之，~沒有對應到員工~的訂單是[**不用列出的**]()|

* [範例(**容易犯錯，觀念錯誤**)]() : 查詢出2005年第4季，所有員工與其訂單相關資料，即使沒有承接訂單的員工也要列出，並依據員工編號遞增排序

錯誤示範 : [陳祥輝範例]()
```SQL
  
```

正確示範 : [必須使用**子查詢**輸出正確的表格先]()
```SQL

```
-----------------
### ２. [RIGHT JOIN或RIGHT OUTER JOIN]()
* **定義** : [返回**右表全部列**，並且對應左表，~沒對應到左表的~***右表列顯示為Null***]()

同理 Left Outer JOIN

-----------------
### ３. [FULL JOIN或FULL OUTER JOIN(MySQL不支援)]()
* **定義** : [外連接查詢能**返回左右表裡的所有記錄**，其中左右表裡能關聯起來的記錄被連接後返回。]()

```SQL
SELECT *
FROM T1
     LEFT JOIN T2 ON T1.Column = T2.Column

UNION ALL

SELECT *
FROM T1
     RIGHT JOIN T2 ON T1.Column = T2.Column
Where T1.Column IS NULL // 只回傳右關聯，左關聯的不需要了
```

-----------------
### ４. [LEFT JOIN EXCLUDING INNER JOIN]()

```SQL
SELECT *
FROM T1
     LEFT JOIN T2 ON T1.Column = T2.Column
WhERE
     T2.Column IS NULL
```

-----------------
### ５. [RIGHT JOIN EXCLUDING INNER JOIN]()

```SQL
SELECT *
FROM T1
     RIGHT JOIN T2 ON T1.Column = T2.Column
WhERE
     T1.Column IS NULL
```

-----------------
### ６. [FULL OUTER JOIN EXCLUDING INNER JOIN]()

```SQL
SELECT *
FROM T1
     LEFT JOIN ON T1.Column = T2.Column
WHERE T2.Column IS NULL
UNION ALL
SELECT *
FROM T2
     RIGHT JOIN ON T1.Column = T1.Column
WHERE T1.Column IS NULL
```

-----------------
## ４. 自我合併
* **定義** : [JOIN的對象**不管是主要還是次要**，***都是自己***，]()

* **目的** : [查詢**資料的階級或階層**和**同一Table中比較列與列的關係**]()

### １. [自我合併+內部合併]()
* **範例**: 將所有業務和業務助理的上司資料列出

| 表單 | 說明 |
|:----:|:-----:|
|主要關聯|**所有業務助理**，[都包含在**員工Table**中]()|
|次要關聯|**所有上級主管**，[也都是<u>公司裡的員工</u>都包含在**員工Table**中]()|

* **作法** : [**只能將員工Table**以<u>別名As的方式</u>分別命名為業務助理和上級主管，兩者**再用內部合併**找出關聯]()

* **內部合併** : [無法查到並列出上司資料，因為上司沒有上級主管]()

```SQL
SELECT
FROM
```

### ２. [自我合併+外部合併]()
* **範例**: [查詢全員工與上司的基本資料，即使沒有上司(老闆)也必須列出]()

| 表單 | 說明 |
|:----:|:-----:|
|主要關聯|**所有業務助理**，[都包含在**員工Table**中]()|
|次要關聯|**所有上級主管**，[也都是<u>公司裡的員工</u>都包含在**員工Table**中]()|

* **作法** : [**只能將員工Table**以<u>別名As的方式</u>分別命名為業務助理和上級主管，兩者**再用外部合併**找出關聯]()

* **外部合併** : [Left可查到並列出上司資料，因為上司沒有上級主管，所以列出為Null]()

```SQL
SELECT
FROM
```

## ５. [SQL 語法](https://github.com/Ian-Liu-1990/SQL-Syntax/wiki)
