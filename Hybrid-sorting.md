[**Writing now...*]  
I have made a hybrid of quicksort,
merge sort and insertion sort
in my another C project,.
Thus, in this project, I have make a QuickMerge.java
that is a hybrid of QuickLog2
and [MergeX.java](http://algs4.cs.princeton.edu/22mergesort/MergeX.java.html).
That is hybrid of merge sort and insertion sort.
of [Robert Sedgewick](http://www.cs.princeton.edu/~rs)
and [Kevin Wayne](http://www.cs.princeton.edu/~wayne)
is a optimized version of mergesort.

QuickInsert is hybrid sorting of quicksort and insertion sort like QuickX.
Type the following commands to make QuickInsert.  

    $ sed s/Log2/Insert/g QuickLog2.java > QuickInsert.java
    $ patch QuickInsert.java QuickInsert.diff
    $ javac -cp :. QuickInsert.java
Compare them.  

    $ for N in 2000000 4000000 8000000; do
    >     ./random.awk $N > data$$
    >     for a in QuickLog2 QuickInsert; do
    >         for i in {1..10}; do
    >            java -cp :../sort/princeton/:. $a < data$$ | awk 'NF>1 {print $NF}'
    >         done | tee esd$$
    >         cat esd$$ | xargs ./esd.awk
    >     done
    > done | awk 'NF>1'
    mean = 1.349	esd = 0.023	  2 %
    mean = 1.366	esd = 0.046	  3 %
    mean = 2.923	esd = 0.030	  1 %
    mean = 2.919	esd = 0.025	  1 %
    mean = 6.257	esd = 0.079	  1 %
    mean = 6.292	esd = 0.091	  1 %
esd is Estimated Standard Deviation.
% is `100 * esd / mean`.
This means that the insertion sort has no effect.  

Sorting algorithm is changed to merge sort
when depth of recursion reached to 1/3
in another project written in C.
However, it is difficult in Java,
because partial array cannot be passed to a method.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)