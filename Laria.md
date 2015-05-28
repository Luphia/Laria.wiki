Laria: Fault-tolerance P2P cloud storage service  
Laria 取自渦蟲 Planarian 一半以上的組成字母，象徵其強大的復原能力  
一如其表面意義，系統中保存的資料只需取回一半以上的組成元素便可以回復成原來的模樣

Focus：高穿透性，高容錯性

# Structure
![](https://github.com/Luphia/Flip/blob/Artista/resources/Laria_structure.png)
## Roles
* Queen: 賦予系統初始架構的核心
* Center: 中介 Trust boundary 內外的訊息交換，具備公開的域名，並可提供一般使用者 web UI 操作 storage
* Authenticator: 位於 Trust boundary 內
* Node: 負責保存所有 storage 的 shard
  * Truster: 可信賴的節點，必須維持 99% 以上的可用率，且每次服務中斷不可超過 10min
  * Stranger: 由一般用戶安裝特定應用程式後而成的一般儲存節點，部分情況也可作為其他用戶的連線跳板
* Observer: 紀錄系統中所有的資源用量，以及節點組成清單

# Feature
![](https://github.com/Luphia/Flip/blob/Artista/resources/consistent_hash_ring.png)
* 半去中心化結構，所有檔案索引資料散布保存於 Truster node，檔案分割產生的 shard 則散布於所有 node，Center 僅保留授權簽署，金鑰託管以及計量功能
* 資料加密機制，所有檔案皆經過分割後並針對各區塊以擁有者的公鑰進行加密，且該對應私鑰僅由擁有者持有，而 Authenticator 會保留所有用戶加密過的私鑰副本
* 分割為 2n 區塊的檔案即使部分區塊遺失，只需回收 n+1 個區塊便可回復為原始檔案
* 當 Center crash 或遭到封鎖時，暨存於系統上的檔案依舊可以正常存取，惟無法上傳新的檔案，直到 Queen 任免新的 Center 為止
* 架構設計參考 Bitcoin 與 Botnet

# Rules
![](https://github.com/Luphia/Flip/blob/Artista/resources/node_connections.png)
![](https://github.com/Luphia/Flip/blob/Artista/resources/block_chain.png)
* 上傳一個檔案必須挖掘一枚代表該檔案的 hashcash, 並經由檔案擁有者, Authenticator 及一定數量的 Truster node 簽署
* 檔案位置與索引資訊的保存位置由 consistent hash ring 推算
* 系統中存在一組由 Truster node 組成的 consistent hash ring, 所有檔案擁有者需要自行觀察 Stranger node 組成一組自己的 consitent hash ring
* 由於每個保存的 shard 都是一個有效的 hashcash, 因此可以推算出個節點的貢獻度
* Truster node 必須確保與所有 Truster node 的連線，而 Stranger node 則必須確保與至少一個 Truster node 的連線
* 所有 Stranger node 的異常不合法的行為都將回報至 Truster node，情況嚴重時經由一半以上 Truster node 簽署即列為黑名單
* Truster node 具有初始組成清單，其後由 Stranger node 累積一定貢獻，並經由半數以上的 Truster node 簽署即可成為 Truster node
* Truster node 在運作不力的情況下，經由半數以上的 Truster node 簽署將會降級為 Stranger node 或黑名單
* Center, Authenticator, Observer 由 Queen 直屬任命，並傳達所有 Truster node
* Queen 非實際存在的節點，具有一組公/私鑰簽署其相關指令，平時並不運作，並採用世襲方式任命

# Algorithm
* Raid2X
* Hashcash
* Blockchain
* Consistent hash ring
* Borgs
* Fast flux