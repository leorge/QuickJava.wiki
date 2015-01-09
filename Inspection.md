[**Writing now**]  
The following inspection was carried out
on a virtual console
launched by Ctrl + Alt + F1~F5
before GUI login
after reboot
on ubuntu 14.04LTS
with 16GiB RAM and 9MiB cache.  

    $ ./inspect | tee result
    #!/bin/sh -v
    for N in 2000000 4000000 8000000; do  echo "N =" $N
        ./random.awk $N > tmp$$
        for a in Merge MergeWary MergeInsert QuickX QuickLog2 QuickMerge StdSort; do
            java -cp :. $a < tmp$$
        done
        echo ""
    done
    N = 2000000
    Merge sec. = 1.776
    MergeWary sec. = 1.78
    MergeInsert sec. = 0.968
    QuickX sec. = 1.609
    QuickLog2 sec. = 1.517
    QuickMerge sec. = 1.24
    Arrays.sort sec. = 1.675
    
    N = 4000000
    Merge sec. = 3.933
    MergeWary sec. = 3.913
    MergeInsert sec. = 2.032
    QuickX sec. = 3.596
    QuickLog2 sec. = 3.323
    QuickMerge sec. = 2.597
    Arrays.sort sec. = 3.477
    
    N = 8000000
    Merge sec. = 8.5
    MergeWary sec. = 8.587
    MergeInsert sec. = 4.348
    QuickX sec. = 7.808
    QuickLog2 sec. = 7.172
    QuickMerge sec. = 5.347
    Arrays.sort sec. = 7.449
[Merge](http://algs4.cs.princeton.edu/22mergesort/Merge.java)
: Merge sort written by Robert Sedgewick and Kevin Wayne  
[MergeWary](https://github.com/leorge/QuickJava/wiki/Merge-sort)
: Double array merge sort  
[MergeInsert](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)
: Hybrid sorting of merge sort and insertion sort  
[QuickX](http://algs4.cs.princeton.edu/23quicksort/QuickX.java)
: Optimized quicksort written by Robert Sedgewick and Kevin Wayne  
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