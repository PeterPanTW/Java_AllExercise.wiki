# **Queue（First In First Out）**
  
![Queue](http://www.tsnien.idv.tw/Java2_WebBook/插圖/chap4/圖%204-16.png)  
_圖 Queue 的運作程序_
  
  
  
佇列(Queue)在資訊系統裡時常用到，是屬於排列順序裝置可以把它當作是一個容器，順序是『先進先出』**(First-In-First-Out, FIFO)**，表示先來的先出去的意思。上圖是 Queue 的儲存結構，它有 Front(前端) 與 Rear(後端) 兩個口，**Front 是資料的出口；Rear 是資料的入口**，也就是資料由 Rear 進入，由 Front 出去。
  
  

![陣列實現 Queue 結構](http://www.tsnien.idv.tw/Java2_WebBook/插圖/chap4/圖%204-17.png)

_圖 陣列實現 Queue 結構_
  
  
  
各種資料結構(Linked List、Tree等等)都可以用來實現 Queue 功能，但我們還是用最簡單的陣列來實現它。  
上圖是陣列佇列結構圖，我們取用一個陣列(假設空間為 50)，佇列出口(Front)固定在陣列 0 位置(queue[0])，佇列入口(Rear)採用游標方式，指示目前佇列可儲存的空閒位置。當資料插入佇列時，則存入 Rear 所指位置，並且將 Rear 內容加一，並判斷是否超載(大於 50)。如果由 Front 取出資料時，則所有資料往前移一位，到 Rear 所指位置為止，並將其內容減一。

