# Lab3 Preview Report 
### Topics
* Network file systems (do not limited to NFS only)   

### Introduce Network file systems
* **Introduction**  
 Network File System(網路檔案系統，NFS)是一種分散式檔案系統協定，其功能旨在允許用戶端主機可以像存取本地儲存一樣通過網路存取伺服器端檔案。 NFS和其他許多協定一樣，是基於Open Network Computing Remote Procedure Call(ONC RPC) 協定之上的。   
NFS在RFCs中是一個開放、標準的協定，任何人或組織都可以依據標準實作它。   
   
* **Related parts of our lab**  
 從LAB中可以看到我們有用到NFS的v3跟v4.1，而v3相較上一代添加的特性則例如：   
支援 64 bit 檔案大小和偏移，(即突破 2GB 檔案大小的限制)。   
支援伺服端的非同步寫操作, 提升寫入效能。   
許多響應報文中額外增加檔案屬性, 避免用到這些屬性時重新取得....等功能    
而v4.1則是基於效能提升的v4額外注重了：為並列存取可橫向擴充功能的集群服務(pNFS擴充功能)提供協定支援。   
    
* **Questions about the topic or our lab**
雖然推測可能是應用方向不同，但還是不太明白既然有較新的v4.1為何還要安裝v3