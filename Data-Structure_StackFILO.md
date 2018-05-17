# **Stack（First In Last Out）**

![Stack](http://www.tsnien.idv.tw/Java2_WebBook/插圖/chap4/圖%204-20.png)
  
  
![Stack2](https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/Data_stack.svg/391px-Data_stack.svg.png)
  

堆疊(Stack)在資訊系統裡時常用到，與 Queue 一樣都是屬於排列順序容器(像是相同型態的變數)集合的資料結構，但他的順序是 **『先進後出』(First-In-Last-Out, FILO)** ，表示先來的後出去的意思。上圖 是Stack 的儲存結構，**他只允許一個出入口，資料進出都由這個口**，多利用 Top 變數來指示目前出入口位置。**另外利用推入(push) 方法來操作將資料推入堆疊內(Top = Top + 1)，與彈出(pop) 方法將資料由堆疊內擠出(Top = Top – 1)。**

