[**Editing now**]  
There should be little number of the current processes for the accurate measurement.
The following inspection was carried out
on a virtual console
launched by Ctrl + Alt + F1~F6
before GUI login
on ubuntu 14.04LTS
with 16GiB RAM, 9MiB cache and 8 core CPU.
Press Ctrl + Alt + F7 to return to GUI.  

    $ ./compare | tee result
    N = 2000000
    Quick3way sec. = 2.234
    QuickRnd sec. = 1.723
    QuickHole sec. = 1.768
    QuickLog2 sec. = 1.433
    QuickInsert sec. = 1.481
    QuickX sec. = 1.655
    Arrays.sort sec. = 1.872
    
    N = 4000000
    Quick3way sec. = 5.264
    QuickRnd sec. = 3.781
    QuickHole sec. = 3.768
    QuickLog2 sec. = 3.177
    QuickInsert sec. = 3.219
    QuickX sec. = 3.59
    Arrays.sort sec. = 3.905
    
    N = 8000000
    Quick3way sec. = 11.649
    QuickRnd sec. = 8.594
    QuickHole sec. = 8.131
    QuickLog2 sec. = 6.882
    QuickInsert sec. = 6.903
    QuickX sec. = 7.825
    Arrays.sort sec. = 8.231

[Merge](http://algs4.cs.princeton.edu/22mergesort/Merge.java)
: Merge sort of Robert  
[MergeWary](https://github.com/leorge/QuickJava/wiki/Merge-sort)
: Double array merge sort  
[MergeInsert](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)
: Hybrid sorting of merge sort and insertion sort  
[QuickX](http://algs4.cs.princeton.edu/23quicksort/QuickX.java)
: Optimized quicksort of Robert Sedgewick  
[QuickLog2](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))
: Quicksort pivot is median of Log2(N)  
[QuickMerge](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)
: Hybrid sorting of quicksort, merge sort and insertion sort  
[Arrays.sort](https://github.com/leorge/QuickJava/blob/master/StdSort.java)
: Java library.  
QuickMerge is not so fast as I expected.
Arrays.sort is faster than Merge and QuickX.
But, MergeInsert is the fastest.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)