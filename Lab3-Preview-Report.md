# Lab3 Preview Report 
### Topics
* **Introduce ARM architecture**
* "**Kernel compilation**" ,"**Modify Root Filesystem**" and "**Test the new kernel and rootfs**" 

### Introduce ARM architecture
* **Introduction**  
 本次實驗會需要安裝"ARM gcc" 也就是讓我們在ARM的架構下安裝交叉編譯器(一個在某個系統平台下可以產生另一個系統平台的執行檔的編譯器)，而ARM架構則是一個32位元精簡指令集（RISC）處理器架構，並且廣泛地使用在許多嵌入式系統設計。而由於節能的特點，ARM處理器非常適用於行動通訊領域，符合其主要設計目標為低成本、高效能、低耗電的特性。
* **Related parts of our lab**  
 這部分在讓我們對於不同系統環境下編譯需要在另一個系統平台所需的程式的方式有所熟悉與認識。  
   
   
### "Kernel compilation" ,"Modify Root Filesystem" and "Test the new kernel and rootfs"   
* **Related parts of our lab**  
 這三部分在上次的實驗中我們已經初步的接觸過了，而這次實驗則是要我們進行實際的使用，例如：配置我們的Kernal，在"Modify Root Filesystem"的部分我們也要去使用OpenCV(OpenCV可用於開發實時的圖像處理、電腦視覺以及模式識別程式。)，並為了OpenCV去設置自動交叉編譯，而這部分便與第一點介紹ARM gcc那有所相關。接下來最後的部分便是結合以上所累積的東西，並結合版子去操作。     