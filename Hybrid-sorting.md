I have inspected some algorithms in another
[C project](https://github.com/leorge/qmisort).
Column positions of the following results are adjusted.
Ignore processing time in microseconds,
because functions generate several information to debug.

    $ N=8000000; src/random.awk $N | Debug/Sort -N $N -2mjV 1
    arguments : -N 8000000 -2mjV 1
    qsort(3)     usec = 5236423 call = 0       compare = 173392655 copy = 0
    qsort_log2() usec = 5555967 call = 4990941 compare = 186628457 copy = 97972463
    merge_sort() usec = 6161658 call = 7999999 compare = 173392657 copy = 181392656
    mi_isort()   usec = 7526718 call = 1048575 compare = 173024544 copy = 8000017
**qsort(3)** calls GNU C library.
qsort(3) and
[**merge_sort()**](https://github.com/leorge/qmisort/blob/master/merge_sort.c)
are merge sort.
Number of comparisons of them are approximately equal,
and less than
[**qsort_log2()**](https://github.com/leorge/qmisort/blob/master/qsort_log2.c)
of quicksort.
[**mi_isort()**](https://github.com/leorge/qmisort/blob/master/merge_insert.c)
is a hybrid sorting of merge sort and insertion sort,
and takes the least comparisons.  
**QuickMerge** is a hybrid of
[**QuickLog2**](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))
and
[**MergeX**](http://algs4.cs.princeton.edu/22mergesort/MergeX.java.html)
written in Java.
MergeX is a hybrid sorting of merge sort and insertion sort written by
[Robert Sedgewick](http://www.cs.princeton.edu/~rs)
and [Kevin Wayne](http://www.cs.princeton.edu/~wayne).
Thus, QuickMerge is a hybrid sorting of quicksort, merge sort and insertion sort.
When depth of recursive call is reached to half (= log2(N) / 2),
quicksort is switched to merge sort.
Comparisons may decrease more than QuickLog2.  

    if (depth == 0) {
        Comparable[] aux = new Comparable[N];
        System.arraycopy(a, lo, aux, 0, N);
        MergeX.sort(aux);
        System.arraycopy(aux, 0, a, lo, N);
        return;
    }
    else {
        depth--;
Compare them.  

    $ ./compare MergeX QuickMerge QuickLog2
    N = 2000000
    MergeX sec. = 1.774
    QuickMerge sec. = 1.551
    QuickLog2 sec. = 1.536

    N = 4000000
    MergeX sec. = 3.95
    QuickMerge sec. = 3.424
    QuickLog2 sec. = 3.262

    N = 8000000
    MergeX sec. = 8.767    
    QuickMerge sec. = 7.514
    QuickLog2 sec. = 7.212
QuickMerge is not faster than QuickLog2.  

**QuickInsert** is hybrid sorting of quicksort and insertion sort.  

    if (N <= CUTOFF) {
        insertionSort(a, lo, hi);    // sames as QuickX
        return;
    }
The following code is in **QuickLog2** .  

    if (N <= CUTOFF) j = lo + ((hi - lo) >> 1);  // middle element
Compare them.  

    $ ./compare QuickInsert QuickLog2
    N = 2000000
    QuickInsert sec. = 1.518
    QuickLog2 sec. = 1.516

    N = 4000000
    QuickInsert sec. = 3.314
    QuickLog2 sec. = 3.32

    N = 8000000
    QuickInsert sec. = 7.232
    QuickLog2 sec. = 7.252
    QuickInsert sec. = 1.677
QuickInsert and QuickLog2 is comparable.
The following result is of accurate measurement with
[esd](https://github.com/leorge/QuickJava/blob/master/esd)
and [esd.awk](https://github.com/leorge/QuickJava/blob/master/esd.awk)

    $ ./esd QuickInsert QuickLog2
    QuickInsert
    mean = 1.527	esd = 0.021	  1 %
    mean = 3.376	esd = 0.053	  2 %
    mean = 7.193	esd = 0.224	  3 %
    QuickLog2
    mean = 1.452	esd = 0.020	  1 %
    mean = 3.156	esd = 0.025	  1 %
    mean = 6.923	esd = 0.057	  1 %
Esd(**E**stimated **S**tandard **D**eviation) is `sqrt(sum((Xi - mean) ^ 2) / (N - 1))`.  
% is `100 * esd / mean`.  
The result means that the insertion sort has no effect.  
When N<=8 comparison between elements,
like "123456" and "123450",
is heavier than while N is large,
like "123456" and "654321",
and median3() compare elements 2 or 3 times.  

    private static int median3(Comparable[] a, int i, int j, int k) {
        return (less(a[i], a[j]) ?
            (less(a[j], a[k]) ? j : less(a[i], a[k]) ? k : i) :
            (less(a[k], a[j]) ? j : less(a[k], a[i]) ? k : i));
    }
The following trace is when N=2 in another C language project.  

    $ (echo 2; echo 1) | Debug/Sort -3V 4 | grep -e ^Start -e cmpstring -e swap
    cmpstring(2, 1) --> 1
    Start qsort_med3() : Quick sort : pivot is median of 3 elements with swaps. Nested loop.
    cmpstring(2, 1) --> 1
    cmpstring(1, 1) --> 0
    cmpstring(1, 2) --> -1
    swap(2, 1)
    cmpstring(2, 1) --> 1
    cmpstring(2, 1) --> 1
    cmpstring(1, 1) --> 0
I think median3() is unnecessary when N is small.  
The following table is a histogram of number of elements passed to a recursive call.  

    $ N=10000; src/random.awk $N | Debug/Sort -N $N -3V 2 | src/nmemb.awk 
    log2(10000)=13  1     2     3    4    5    6    7   8   9   10  11  12  13	sum
    qsort_med3()    2416  1522  898  489  249  135  58  36  16  10  5   1   2   5837
Number of calls when N < 8(=2^3) is 2416+1522=3938.
This is 2/3 of total calls(=5837).
Therefore I choose a middle element as a pivot when N<=CUTOFF.
CUTOFF is 8 to compare with QuickX.
This choice is not slower than insertion sort.

I can't expect introsort,
because copies and comparisons of heapsort are roughly 2 times of quicksort.  

    arguments : -N 8000000 -2HV 1
    qsort(3)     usec = 5898980  call = 0         compare = 173394581 copy = 0
    qsort_log2() usec = 6185388  call = 4985456   compare = 186597094 copy = 97914338
    heap_sort()  usec = 14765773 call = 180388365 compare = 342353416 copy = 207536670
I failed to find an effective hybrid sorting in Java.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Arrays.sort](https://github.com/leorge/QuickJava/wiki/Arrays.sort)