[**Writing now...*]
QuickX is a hybrid sort with insertion sort.
QuickInsert is also a hybrid sorting of QuickLog2 and Insertion sort.  
Type the following command to make QuickInsert.  

    $ sed s/Log2/Insert/g QuickLog2.java > QuickInsert.java
    $ patch QuickInsert.java QuickInsert.diff
    $ javac -cp :. QuickInsert.java
Compare them.  

    $ ./compare QuickX QuickLog2 QuickInsert

***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)