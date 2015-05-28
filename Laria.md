Laria: Fault-tolerance P2P cloud storage service  
Laria 取自渦蟲 Planarian 一半以上的組成字母，象徵其強大的復原能力  
一如其表面意義，系統中保存的資料只需取回一半以上的組成元素便可以回復成原來的模樣

# Structure
![](https://github.com/Luphia/Flip/blob/Artista/resources/Laria_structure.png)
## Roles
* Queen
* Center
* Authenticator
* Node
  * Truster
  * Stranger
* Observer

# Feature
![](https://github.com/Luphia/Flip/blob/Artista/resources/consistent_hash_ring.png)
* 半去中心化結構，所有檔案索引資料散布保存於 Truster node，檔案分割產生的 shard 則散布於所有 node
* 資料加密機制，所有檔案皆經過分割後並針對各區塊以擁有者的公鑰進行加密，且該對應私鑰僅由擁有者持有，而 Authenticator 會保留所有用戶加密過的私鑰副本
* 分割為 2n 區塊的檔案即使部分區塊遺失，只需回收 n+1 個區塊便可回復為原始檔案
* 架構設計參考 Bitcoin 與 Botnet

# Rules
* 上傳一個檔案必須挖掘一枚代表該檔案的 hashcash, 並經由檔案擁有者, Authenticator 及一定數量的 Truster node 簽署
* 檔案位置與索引資訊的保存位置由 consistent hash ring 推算
* 系統中存在一組由 Truster node 組成的 consistent hash ring, 所有檔案擁有者需要自行觀察 Stranger node 組成一組自己的 consitent hash ring
* 由於每個保存的 shard 都是一個有效的 hashcash, 因此可以推算出個節點的貢獻度
* 
* Center, Authenticator, Observer 由 Queen 直屬任命，並傳達所有 Truster node