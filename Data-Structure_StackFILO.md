# **Stack（First In Last Out）**

![Stack](http://www.tsnien.idv.tw/Java2_WebBook/插圖/chap4/圖%204-20.png)
  
  
![Stack2](https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/Data_stack.svg/391px-Data_stack.svg.png)
  

堆疊(Stack)在資訊系統裡時常用到，與 Queue 一樣都是屬於排列順序容器(像是相同型態的變數)集合的資料結構，但他的順序是 **『先進後出』(First-In-Last-Out, FILO)** ，表示先來的後出去的意思。上圖 是Stack 的儲存結構，**他只允許一個出入口，資料進出都由這個口**，多利用 Top 變數來指示目前出入口位置。**另外利用推入(push) 方法來操作將資料推入堆疊內(Top = Top + 1)，與彈出(pop) 方法將資料由堆疊內擠出(Top = Top – 1)。**

讓我們舉個例子：我曾經在餐廳當過外場服務生，需要隨時留意顧客手上的盤子有沒有過度使用需不需要更換。每次我都要從餐廳內場拿一疊盤子在手中到外場去更換顧客的盤子，但基於安全性每次拿只能拿一個最多手上只能有十個盤子，而這個動作就是 Stack，先拿的盤子會是最後更換的盤子。
  
每當執行一次 "push" 就相當於往上再疊一個盤子，而執行一次 "pop" 則像是拿走最上面的那一個盤子幫顧客更換。
我們可以發現：由於越晚疊入的盤子(資料)在越上層，因此是這個盤子(資料)是越早被取下來的。而這種資料操作方式，我們就稱之為 『先進後出』(First-In-Last-Out, FILO)。
  
也因為這種特性，堆疊的應用範圍相當的廣。像是程式設計函式(function)的呼叫(call)與返回(return)、河內塔(Towers of Hanoi)、算術式轉換等等。這些應用我以後會找機會一一說明，在此不加贅述。

在程式語言中，要實現堆疊有許多種方法，最簡單的方式就是使用陣列模擬。即定義一個大小為 MAX_SIZE 的陣列，並使用一個變數 top 來表示堆疊的頂端，詳細教學實做請參考：" **Array_Stack_MazeGame 新增走迷宮演練（運用 Stack FILO 及 push、pop）** "