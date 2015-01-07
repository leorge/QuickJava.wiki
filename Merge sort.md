*[Writing now...]*  
[Merge.java](http://algs4.cs.princeton.edu/22mergesort/Merge.java)
copies partial array many times
written by Robert Sedgewick and Kevin Wayne.
I suggest to use copied array and original array alternatively.
I named it **Double Array Merge Sort**.  
Type following commands to make MergeWary.java
with [MergeWary.diff](https://github.com/leorge/QuickJava/blob/master/MergeWary.diff).  

    $ wget http://algs4.cs.princeton.edu/22mergesort/Merge.java
    $ patch Merge.java Merge.diff    # to output elapsed time
    $ javac Merge.java
    $ sed s/Merge/MergeWary/g Merge.java > MergeWary.java
    $ patch MergeWary.java MergeWary.diff
    $ javac MergeWary.java
And I have also completed **Index mergesort** in Merge.java.  
Type following commands to make MergeWidx.java.  

    $ sed s/Wary/Widx/g MergeWary.java > MergeWidx.java
    $ patch MergeWidx.java MergeWidx.diff
    $ javac MergeWidx.java
MergeWidx.java use 2 index alternatively.
So, I named this **Double Index Merge Sort**.  
Compare them.  

    $ for N in 2000000 4000000 8000000; do echo "N = " $N
    > ./random.awk $N | tee tmp$$ | java -cp :. Merge
    > java -cp :. MergeWary < tmp$$
    > java -cp :. MergeWidx < tmp$$
    > echo ""; done
    N =  2000000
    Merge sec. = 2.247
    MergeWary sec. = 2.133
    MergeWidx sec. = 2.977

    N =  4000000
    Merge sec. = 5.143
    MergeWary sec. = 4.803
    MergeWidx sec. = 6.881

    N =  8000000
    Merge sec. = 12.821
    MergeWary sec. = 12.352
    MergeWidx sec. = 15.089
Double array merge sort is faster than origitnal merge sort.
However, Double index merge sort is slower than them.
I guess that indirect access **`a[index[i]]`** is expensive.
Therefore I give up to use
[nibble insertion sort](https://github.com/leorge/qmisort/wiki/Insertion-sort).
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)