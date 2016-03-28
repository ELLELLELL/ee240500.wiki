# Lab7 Preview Report 
### Topics
* Source code debugger   
* System emulator (e.g., QEMU)   

### Introduce Source code debugger   
* **Introduction**  
  Debugger(除錯器)一種用於偵錯其它程式的電腦程式及工具。能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡有問題時，這技術將是非常有用的。但是將程式運行在除錯器之下，這將比直接在運作的平台以及處理器上執行還要來得慢。一個好的除錯器存在的重要性不誇張。就算一個程式語言/平台在電腦的行程裡運作非常良好。有無除錯器以及除錯器的好壞，對於一個程式語言及平台來說，經常是能不能正常執行的重要因素。總之，軟體要能夠（或經常）執行在不同的除錯器下進行測試，是非常重要的。不過由於除錯器出現將做對軟體程式的內部時間的不可避免的變動。所以，即使是一個幾近完美的除錯器，在多工環境或分散式系統下，它也會更難去測試到執行時（runtime）的問題。一個除錯器除了能夠用來除錯（debug），同樣的，它也經常被用來作為破解軟體的工具，像是用來跳過軟體的防拷貝保護，還有破解序號驗證，以及其它軟體保護功能。
   
* **Related parts of our lab**  
 根據LAB說明我們的debugger屬於source-level software debugger即可以顯示出錯誤所在位置的原始碼。而很明顯的debugger就是拿來debug的，因此，我們在這次的LAB中要來熟悉我們的debuger以便之後能妥善運用。 　
    
### Introduce System emulator (e.g., QEMU)   
* **Introduction**  
  System emulator(系統仿真器)，其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境。而本次LAB用到的QEMU是一套由Fabrice Bellard所編寫的模擬處理器的自由軟體。它與Bochs，PearPC近似，但其具有某些後兩者所不具備的特性，如高速度及跨平台的特性。經由kqemu這個開源的加速器，QEMU能模擬至接近真實電腦的速度。   
QEMU有兩種主要運作模式：   
User mode模擬模式，亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。而Wine及Dosemu是其主要目標。   
System mode模擬模式，亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。   
   
* **Related parts of our lab**  
 本次LAB中會使用QEMU來模擬別的系統環境以此狀態下來執行程式並使用剛剛說的debugger來為我們的程式進行debugger。