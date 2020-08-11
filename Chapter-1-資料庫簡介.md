## Data Model
* 定義 : 抽象的整合觀念，**描述資料庫中資料的特性，包括資料本身、資料間的關係和資料的限制條件**，對應ANSI/SPARC三層資料庫架構

## 資料模型(Data Model)基礎(Infrastructure)
1. **概念資料模型** : 以概念方式**描述使用者認知的資料**，使用幾何圖形符號來建立資料模型
* 例如 : 實體關聯模型(EntityRelationship Model，簡稱E-R Model) : **基礎元素**是建構在**實體和關聯**

2. **邏輯資料模型** : **使用特定資料庫類型建立**的資料模型
* 例如：關聯式資料模型
* 各階短發展
    1. 階層式資料庫模型(Hierarchical Database Model) 
    * 定義 : 資料是由階層式的樹狀結構組成，使用父子關聯指標來連接記錄集合父記錄可以擁有多個子記錄，子記錄只能擁有一個父記錄
    * 組成 : 記錄型態(Record Type)，父子關聯型態(一對多)，一個父記錄型態（Parent Record Type）關聯到多個子記錄型態

    2. 網路式資料庫模型(Network Database Model)
    * 定義 : 使用"連接"(link)來連結記錄集合，父記錄可以擁有多個子記錄，子記錄也能擁有多個父記錄
    * 組成 : 記錄型態(Record Type)，連接型態（一對多）描述兩個記錄型態之間的關係，從擁有者型態（Owner Type）關聯到多個成員型態

    3. **關聯式資料庫模型（Relational Database Model）** : 主要**3種元素**
         1. **資料結構(Data Structures)** : 資料的組成方式是**欄和列組成的表格**
 
         2. **資料操作或運算(Data Manipulation或Operations)** : **新增、刪除、更新、和查詢等指令**
 
         3. **完整性限制條件(Integrity Constraints)** : 維護資料**完整性，確保資料是一致的**

    4. 物件導向式資料庫模型（Object-Oriented Database Model）


3. **實體資料模型** : 描述ANSI/SPARC三層資料庫架構**的內部層資料**，針對資料庫管理系統，建立實際架構，資料模型**顯示資料如何實作**和**儲存在資料庫**

 
