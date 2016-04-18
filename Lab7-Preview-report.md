# Lab7 Preview Report 
### Topics
* Source code debugger   
* System emulator (e.g., QEMU)   

### Introduce Source code debugger   
* **Introduction**  
  Debugger(除錯器)一種用於偵錯其它程式的電腦程式及工具。這技術是非常有用的。但是將程式運行在除錯器之下，這比直接在運作的平台以及處理器上執行還要來得慢。一個好的除錯器存在的重要性不誇張。就算一個程式語言/平台在電腦的行程裡運作非常良好。有無除錯器以及除錯器的好壞，對於一個程式語言及平台來說，經常是能不能正常執行的重要因素。一個除錯器除了能夠用來除錯（debug），同樣的，它也經常被用來作為破解軟體的工具，像是用來跳過軟體的防拷貝保護，還有破解序號驗證，以及其它軟體保護功能。
   
* **Related parts of our lab**  
 根據LAB說明我們的debugger屬於source-level software debugger即可以顯示出錯誤所在位置的原始碼。而很明顯的debugger就是拿來debug的，因此，我們在這次的LAB中要來熟悉我們的debuger以便之後能妥善運用。 　
   
* **Question**     
根據查到的資料Debugger似乎是相當重要的東西，但以往學到的程式設計看來並沒有提到這項東西，所以Debugger是否是只用於較大較容易出錯或是不能出錯的程式?以及我們將要執行的東西既然可以通過外在的程式進行更正那位甚麼不能在將要執行程式內就進行更正呢?   
    
### Introduce System emulator (e.g., QEMU)   
* **Introduction**  
  System emulator(系統仿真器)，其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境。而本次LAB用到的QEMU是一套由Fabrice Bellard所編寫的模擬處理器的自由軟體。它與Bochs，PearPC近似，但其具有某些後兩者所不具備的特性，如高速度及跨平台的特性。經由kqemu這個開源的加速器，QEMU能模擬至接近真實電腦的速度。   
QEMU有兩種主要運作模式：   
User mode模擬模式，亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。而Wine及Dosemu是其主要目標。   
System mode模擬模式，亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。   
   
* **Related parts of our lab**  
 本次LAB中會使用QEMU來模擬別的系統環境以此狀態下來執行程式並使用剛剛說的debugger來為我們的程式進行debugger。
   
