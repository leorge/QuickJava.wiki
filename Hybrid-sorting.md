[*Writing now*...]  
I made a hybrid sorting of merge sort and insertion sort.  
Type the following commands to make MergeInsert.java

    $ sed s/Wary/Insert/g MergeWary.java > MergeInsert.java
    $ patch MergeInsert.java MergeInsert.diff
    $ javac -cp :. MergeInsert.java

Compare them.  

    N = 2000000
    MergeWary sec. = 2.104
    MergeInsert sec. = 1.229
    
    N = 4000000
    MergeWary sec. = 4.916
    MergeInsert sec. = 2.621
    
    N = 8000000
    MergeWary sec. = 11.387
    MergeInsert sec. = 5.431
The following code is the insertion sort.  

    // sort from a[lo] to a[hi] using insertion sort using a hole.
    private static void insertionSort(Comparable[] a, int lo, int hi) {
        for (int i = lo; i <= hi; i++) {
            Comparable v = a[i];
            int j;
            for (j = i; j > lo && less(v, a[j-1]); j--) a[j-1] = a[j];	// slide
            a[j] = v;
        }
    }
This is not fast algorithm,
but MergeInsert is faster than MergeWary.
Insertion sort is called when N<8.
So, I guess this is a benefit of CPU cache.  
[QuickLog2](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))
is faster than MergeWary.
The following result is copied from the page.  

    N = 2000000
    QuickX sec. = 1.643
    QuickLog2 sec. = 1.521

    N = 4000000
    QuickX sec. = 3.528
    QuickLog2 sec. = 3.264

    N = 8000000
    QuickX sec. = 7.614
    QuickLog2 sec. = 7.178
Hybrid sorting of quicksort, merge sort and insertion sort may be faster than
merge and insertion sort.  
Type the following commands to make QuickMerge.  

    $ sed s/Log2/Merge/g QsortLog2.java > QsortMerge.java
    $ patch QsortMerge.java QsortMerge.diff
    $ javac QsortMerge
The result is in the next page.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Merge sort](https://github.com/leorge/QuickJava/wiki/Merge-sort)  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)