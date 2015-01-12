[**Writing now...*]  
QuickX is a hybrid sort with insertion sort.
QuickInsert is also a hybrid sorting of QuickLog2 and Insertion sort.  
Type the following command to make QuickInsert.  

    $ sed s/Log2/Insert/g QuickLog2.java > QuickInsert.java
    $ patch QuickInsert.java QuickInsert.diff
    $ javac -cp :. QuickInsert.java
Compare them.  

    $ ./compare QuickX QuickLog2 QuickInsert
    N = 2000000
    QuickX sec. = 2.153
    QuickLog2 sec. = 2.095
    QuickInsert sec. = 2.09

    N = 4000000
    QuickX sec. = 4.745
    QuickLog2 sec. = 4.68
    QuickInsert sec. = 4.37

    N = 8000000
    QuickX sec. = 12.086
    QuickLog2 sec. = 10.996
    QuickInsert sec. = 10.945
The accurate measurement is necessary.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)