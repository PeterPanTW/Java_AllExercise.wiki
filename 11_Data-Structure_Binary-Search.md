# **Binary Search（二分搜尋法）：**


![終極密碼](http://www.tsnien.idv.tw/Java2_WebBook/插圖/chap4/圖%204-8.png)


**『二分搜尋法』是由已排序（由大到小或由小到大排列）的陣列裡，搜尋某一筆資料**，上圖為其運作程序。

假設 a 陣列已由小到大排序完成（a[low] ~ a[high]），key 變數儲存想尋找的資料，首先比對 a 陣列的中間元素（mid）的內容，  
如果 key = a [mid]，則資料找到；key < a[mid]，則表示資料位於a[low] 與 a[mid] 之間，則 mid 取代 high；如果 key > a[mid]，  
則資料位於 a[mid] ~ a[high] 之間，mid 取代 low 內容。

沒有找到資料的話，則搜尋目標移到前半段或後半段繼續尋找，但還是由 a[low] ~ a[high] 搜尋（low 或 high 可能會改變）；如此依此類推，一直到找到資料或搜尋完畢為止。由此可見，此演算法**每次將所有陣列資料缺切一半，再決定位於前段或後段，因此稱之為『二分搜尋法』。**

嘿嘿～～是不是很像你我曾經玩過的**終極密碼遊戲**呢？

終極密碼遊戲規則：  
使用的數字可自定，一般是 0　~　100  一位玩家做為莊家，從使用的數字中選擇了一個數字後不告訴其他人。然後另外兩位玩家輪流喊數字，先喊到莊家選的數字的人就輸了。  
![終極密碼](http://peterstratton.com/img/LinearSearch/LinearSearch.png)

二分搜尋法較困難的地方是，如果找不到資料，如何去判斷與結束。  
其實，我們可以掌握一個重點，當 high 還是大於 low 的時候，表示還有資料未搜尋到；如果 high 小於或等於 low 時，表示已搜尋完所有資料，還未找到資料，則表示沒有該筆資料。

詳細程式介紹請到 => **Java_AllExercise/ Java_ArrayDataStructure/ Array_Sequence_BinarySearch.java** 會有更深的體會!!
