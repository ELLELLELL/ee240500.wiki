# Lab8 preview report
### Topics
* Introduce Linux device driver   
* Introduce GPIO and I2C   
   
### Introduce Linux device driver   
* **Introduction**   
Linux下的裝置有三種基本類型：字元裝置，塊裝置和網路介面。其驅動程式的撰寫必須符合核心所定義的＂架構＂，因為Linux驅動程式是和核心一起運行的，任何驅動程式設計錯誤，都可能導致kernel panic


* **Related parts of our lab**   
這次的LAB是讓我們學習Linux device drivers的 structure  
   
   
### Introduce GPIO and I2C  
* **Introduction**   
  GPIO(General Purpose I/O)功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用，GPIO可用作以下用途：  
1.GPI：GPI即是從外部給CPU signal   
2.GPO：GPO則是相對GPI是從CPU發出的signal  
3.alternative function：這是特定的function如camera,HDMI,keypad。以HDMI為例:可以接到HDMI的hpd當hot plug detect,或是CEC作進階控制。   
   
  I²C（Inter-Integrated Circuit)為I²C Bus簡稱，中文為積體電路匯流排。I²C在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。I²C被應用在簡單且其製造成本較傳輸速度更為要求的週邊上如：1.存取低速的數位類比轉換器（DAC）。2.存取低速的類比數位轉換器（ADC）。   
而I²C的另一個強大用途在於微控制器的應用，利用兩根通用的輸入輸出接腳及軟體的規劃，可以讓微控制器控制一個小型網路。像I²C這樣的匯流排之所以流行起來，是因為電腦工程師發現到對於整合電路設計而言，許多的製造成本源自於封裝尺寸及接腳數量。更小的包裝通常能夠減少重量及電源的消耗，這對於行動電話及手持式電腦而言格外重要。   

* **Related parts of our lab**   
這次的LAB是讓我們熟悉Nitrogen6X的GPIO pins以及I²C的應用。  
 


