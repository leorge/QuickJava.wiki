[**Writing now...*]  
QuickX is a hybrid sort with insertion sort.
QuickInsert is also a hybrid sorting of QuickLog2 and Insertion sort.  
Type the following command to make QuickInsert.  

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
The following list is histogram of left/(left+right)
in elements measured with qsort_log2() written in C.
Left index is log2(n).

    qsort_log2()   0.0    0.1    0.2    0.3    0.4    0.5    0.6    0.7    0.8    0.9    1
    00             286765                                                                75591
    01             123104               32606         62702         33750                56801
    02             70328  4407   19214  31855  17748  28929  18258  13555  40549  4694   27746
    03             4999   11879  13766  23648  24197  23947  22167  14317  15522  6600   
    04             1647   5886   9521   12714  14809  13926  14207  10883  8827   4109   323
    05             60     1326   3789   6750   8714   9354   8333   6144   3376   900    14
    06             27     654    1941   3390   4497   4918   4487   3321   1852   525    17
    07             1      177    719    1679   2540   2751   2381   1592   736    137    4
    08                    86     365    852    1251   1423   1220   879    353    61     1
    09                    23     148    401    628    777    676    353    147    14      
    10                    6      73     195    345    362    332    192    62     8       
    11                           22     89     185    209    163    109    30     2      1
    12                    2      10     35     97     105    87     31     15     1       
    13                           2      29     45     57     42     17     5              
    14                           3      9      17     36     15     11     5      1       
    15                           1      8      19     11     7      2      1               
    16                                  5      4      8      5
    17                                         3      4      6       2
    18                                         3      2
    19                                         2      1
    20                                                       2
Sorting algorithm is changed to merge sort
when depth of recursion reached to 1/3
in another project written in C.
However, it is difficult in Java,
because partial array cannot be passed to a method.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)