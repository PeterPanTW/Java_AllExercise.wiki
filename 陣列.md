**陣列（Array）** 是一群相同『資料型態』的變數整合而成的另一種變數，並使用一個共用的參考名稱。其中『資料型態』可以是一般基本資料型態（如 int、float、double...等），也可以是一個『物件』型態（如 String...等）。

如圖所示（ 長度為8 (0~7) 的一維陣列結構），陣列 a 包含了 8 個相同資料型態（int）的變數，這些變數各自獨立的，也可分別儲存資料，之間並不相衝突；但為了使這些資料之間也某些連帶關係，利用相同的變數名稱（如 a），各自給予獨立的指標（a[i]，i = 0, …, 7）。
![Array](http://www.tsnien.idv.tw/Java1_WebBook/插圖/chap7/圖%207-1.png)

將資料儲存於陣列後，可以做排序、組合、搜尋等動作，是最基本的 **資料結構 (Data Structure)** 模型。

**『一維陣列』（One dimension array）** 表示只有一行或一列的資料結構，但一列陣列可能包含若干個行；一行陣列也可能包含多個列的結構，如上圖所示。一維陣列僅需要一個指標變數（如 i）來索引陣列中哪一個元素（如 a[i]，i = 3）。

`Java 宣告陣列的基本語法說明如下：`   
            `Data_type Array_name[];`  
            `Array_name = new Data_type[number];`             
        `範例：`    
            `int course[];`     
            `course = new int[20];      範例亦可簡寫成：int[] course = new int[20]`     
    
`另一種宣告語法：`    
            `Data_type[] Array_name = new Data_type[num];`    
            `Array_name.length() = num;`    
        `範例：`    
            `int [] course =new int [20];`   
            `course.length() = 20;`   

**陣列宣告並給予初值：**    
            `Data_type Array_name[] = { …};`              
        `範例：`    
             `int course[] = {89, 90, 60, 70, 80};     //course.length = 5`    

上述執行後，會產生 5 個元素，分別是 course[0] = 89、course[1] = 90、course[2] = 60、course[3] = 70 與 course[4] = 80，
以及 course.length = 5。

`更多範例說明如下：`    
            `float weight = new float[30];`    
            `說明：宣告 weight 陣列變數為浮點數型態。產生 30 個浮點數元素；weight.length=30。`    
      `使用字串：`    
            `string names = new string 5 string name1 = names[20];`   
            `說明：宣告 names 陣列變數為字串型態。產生 20 個字串元素；names.length=20。`   



**『二維陣列』（Two Dimensional Arrays）** 陣列是由若干個相同資料型態的變數整合而成，變數的排列格式也延伸了不同的陣列格式。如果所有變數排列成一行或一列，則稱之為『一維陣列』（如 array[]）；如果排列成平面形狀，則稱為『二維陣列』（如 array[][]）；如果是立體形狀，則為『三維陣列』（如 array[][][]）；如是四度空間型態，則是『四維陣列』（如 array[][][][]），其中每一維都需要一個變數作為指標，索引其相對位置。各種陣列型態都有其運用範圍，如沒有特殊情況的話，還是一維與二維陣列的應用最普遍。

將變數排列成『縱橫』的平面形狀，則稱之為『二維陣列』，如下圖所示。二維陣列需要兩個位置指標，如 score[x][y] 變數，前面指標（如 x）是標示第幾行數（由 0 開始）； 第二個指標（如 y），則標示第幾列數；如是 4 * 3 陣列共計有 12 個相同型態（int）變數的元素。另外，陣列被宣告完成之後（如 int score[][] = { ..}），則 score.length 變數儲存該陣列的行數；又 score[x].length 儲存該行（x）元素的數目（即是列數目）。**可以想像成[][]第一個[]是Row;第二個[]是Column**

![二維陣列](http://www.tsnien.idv.tw/Java1_WebBook/插圖/chap7/圖%207-6.png)



Java 宣告二維陣列的基本語法說明如下：

        Data_type[][] name = new Data_type[num1][num2];             
        範例1：int[][] score = new int [20][10];  

        Data_type Array_name[] []= { …};             
        範例2：int score[][] = {{1, 2, 3},{4, 5, 6},{7, 8, 9},{10, 11, 12}}; 

第一行語法是宣告產生二維陣列，第二行則再給予初值。     
如敘述句如：int [] [] score = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}, {10, 11, 12}};則產生各個元素與變數內容如下：      
score[0][0] = 1, score[0][1]=2, score[0][2]=3  =>score[0].length=3    
score[1][0] = 4, score[1][1]=5, score[1][2]=6  =>score[1].length=3    
score[2][0] = 7, score[2][1]=8, score[2][2]=9  =>score[2].length=3    
score[3][0] = 10, score[3][1]=11, score[3][2]=12  =>score[3].length=3  
