I have inspected some algorithms in another
[C project](https://github.com/leorge/qmisort).
Column positions of the following results are adjusted.  
Ignore processing time in microseconds,
because functions generate several information to debug.

    $ for N in 2000000 4000000 8000000; do
    >     src/random.awk $N | Debug/Sort -N $N -2mjV 1
    > echo ""; done
    arguments : -N 2000000 -2mjV 1
    qsort(3)       usec = 1174709  call = 0        compare = 39348794   copy = 0
    qsort_log2()   usec = 1255528  call = 1247714  compare = 42734338   copy = 22482945
    merge_sort()   usec = 1417852  call = 1999999  compare = 39348794   copy = 41348793
    mi_isort()     usec = 1583658  call = 262143   compare = 39255005   copy = 2000010

    arguments : -N 4000000 -2mjV 1
    qsort(3)       usec = 2508656  call = 0        compare = 82697953   copy = 0
    qsort_log2()   usec = 2643495  call = 2494855  compare = 89194153   copy = 47002160
    merge_sort()   usec = 2916962  call = 3999999  compare = 82697952   copy = 86697951
    mi_isort()     usec = 3452127  call = 524287   compare = 82513033   copy = 4000016

    arguments : -N 8000000 -2mjV 1
    qsort(3)       usec = 5236423  call = 0        compare = 173392655  copy = 0
    qsort_log2()   usec = 5555967  call = 4990941  compare = 186628457  copy = 97972463
    merge_sort()   usec = 6161658  call = 7999999  compare = 173392657  copy = 181392656
    mi_isort()     usec = 7526718  call = 1048575  compare = 173024544  copy = 8000017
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
and is the least comparisons.  
**QuickMerge** is a hybrid of
[**QuickLog2**](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))
and
[**MergeX**](http://algs4.cs.princeton.edu/22mergesort/MergeX.java.html).
MergeX is a hybrid sorting of merge sort and insertion sort written by
[Robert Sedgewick](http://www.cs.princeton.edu/~rs)
and [Kevin Wayne](http://www.cs.princeton.edu/~wayne).
Thus, QuickMerge is a hybrid sorting of quicksort, merge sort and insertion sort.
When depth of recursive call is reached to half (= log2(N) / 2),
quicksort is switched to merge sort.
Comparisons would be decreased from QuickLog2.  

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
**QuickInsert** is hybrid sorting of quicksort and insertion sort like **QuickX**.  

    if (N <= CUTOFF) {
        insertionSort(a, lo, hi);
        return;
    }

Compare them.  

    $ ./compare QuickInsert QuickLog2
    N = 2000000
    QuickInsert sec. = 1.677
    QuickLog2 sec. = 1.532

    N = 4000000
    QuickInsert sec. = 3.333
    QuickLog2 sec. = 3.333

    N = 8000000
    QuickInsert sec. = 7.07
    QuickLog2 sec. = 7.095
QuickInsert and QuickLog2 is comparable.
The following result is accurate measurement with
[esd](https://github.com/leorge/QuickJava/blob/master/esd)
and [esd.awk](https://github.com/leorge/QuickJava/blob/master/esd.awk)

    $ ./esd QuickInsert QuickLog2
    QuickInsert
    mean = 1.556	esd = 0.012	  1 %
    mean = 3.397	esd = 0.040	  1 %
    mean = 7.482	esd = 0.057	  1 %
    QuickLog2
    mean = 1.593	esd = 0.026	  2 %
    mean = 3.463	esd = 0.023	  1 %
    mean = 7.495	esd = 0.059	  1 %
Esd(**E**stimated **S**tandard **D**eviation) is `sqrt(sum((Xi - mean) ^ 2) / (N - 1))`.  
% is `100 * esd / mean`.  
The result means that the insertion sort has no effect.  
I don't expect on introsort,
because comparisons of heapsort is about double of quicksort.  

    $ N=2000000; src/random.awk $N | Debug/Sort -N $N -HV 1
    arguments : -N 2000000 -HV 1
    qsort(3)     usec = 1216465  call = 0         compare = 39349048  copy = 0
    heap_sort()  usec = 2559825  call = 41096302  compare = 77586908  copy = 47882878
I failed to find an effective hybrid sorting in Java.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Arrays.sort](https://github.com/leorge/QuickJava/wiki/Arrays.sort)