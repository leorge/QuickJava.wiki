I suggest to select a median of random log2(N) elements
as a pivot while N is big.
The following code is a pivot choice in
[QuickLog2.java](https://github.com/leorge/QuickJava/blob/master/QuickLog2.diff).  

    private static final int CUTOFF = 40;  // cutoff to middle pivot, must be >= 1
    private static final double rand = StdRandom.uniform();	// [0, 1)
                    :
                    :
    if (N == 2) {
        if (less(a[hi], a[lo])) exch(a, lo, hi);
        return;
    }
    if (N <= CUTOFF) j = lo + (hi - lo) / 2;     // middle element
    else {
        int L = ((int)(Math.log(N) / Log2) - 1) | 1;    // odd(log2(N))
        int[] index = new int[L];
        int D = (int)(N / L);       // Block size (= Distance)
        j = lo + (int)(D * rand);
        for (i = 0; i < L; i++, j += D) index[i] = j;  // pickup
        sortIndex(a, index, 0, L - 1);
        j = index[L >> 1];          // middle index
    }
Compare QuickLog2 to QuickX.   

    $ ./compare QuickX QuickLog2
    N = 2000000
    QuickX sec. = 1.637
    QuickLog2 sec. = 1.484

    N = 4000000
    QuickX sec. = 3.681
    QuickLog2 sec. = 3.358

    N = 8000000
    QuickX sec. = 7.79
    QuickLog2 sec. = 6.975
QuickLog2 is faster than QuickX.  
The following list is histogram of left/(left+right)
in elements gotten in C project.
Left index is log2(n).  

    While N > 8 pivot is median of Log2(N), else middle.
        0.0    0.1    0.2    0.3    0.4    0.5    0.6    0.7    0.8    0.9    1
    00  286765                                                                75591
    01  123104               32606         62702         33750                56801
    02  70328  4407   19214  31855  17748  28929  18258  13555  40549  4694   27746
    03  4999   11879  13766  23648  24197  23947  22167  14317  15522  6600   
    04  1647   5886   9521   12714  14809  13926  14207  10883  8827   4109   323
    05  60     1326   3789   6750   8714   9354   8333   6144   3376   900    14
    06  27     654    1941   3390   4497   4918   4487   3321   1852   525    17
    07  1      177    719    1679   2540   2751   2381   1592   736    137    4
    08         86     365    852    1251   1423   1220   879    353    61     1
    09         23     148    401    628    777    676    353    147    14      
    10         6      73     195    345    362    332    192    62     8       
    11                22     89     185    209    163    109    30     2      1
    12         2      10     35     97     105    87     31     15     1       
    13                2      29     45     57     42     17     5              
    14                3      9      17     36     15     11     5      1       
    15                1      8      19     11     7      2      1               
    16                       5      4      8      5
    17                              3      4      6       2
    18                              3      2
    19                              2      1
    20                                            2
Very sharp like an arrowhead.

    pivot is median of 3.
       0.0    0.1    0.2    0.3    0.4    0.5    0.6    0.7    0.8    0.9    1
    01                      251512        800991        101977
    02        4509   25592  80603  81670  157212 55097  28407  46282  2881
    03        9124   15549  31954  39900  47327  36472  21396  21327  6588
    04 469    5518   10726  14757  17034  19132  16864  13177  11423  5193   426
    05 431    3482   5573   7217   7943   8881   7849   6776   5788   3489   385
    06 382    1857   2746   3447   4079   4142   3956   3398   2792   1915   383
    07 244    968    1373   1741   1929   2050   1959   1721   1360   1009   254
    08 137    469    667    847    928    1048   1002   884    722    471    109
    09 79     223    352    424    499    475    489    414    332    247    65
    10 29     128    173    207    241    241    264    218    174    133    27
    11 15     60     90     115    115    114    116    102    90     58     20
    12 8      35     46     45     56     67     58     60     52     29     12
    13 4      20     34     34     25     27     24     22     18     17     8
    14        4      11     12     11     11     24     14     11     10     2
    15        6      9      7      9      5      4      11     6      3      2
    16        1      1      2      6      5      3      4      1      6
    17                      3      3      1      2      1      1      1
    18        1      4      1      1             1      1      1      2
    19                                                  1
    20                                           1      1
    21               1
Not sharp.
Median of Log2(N) is more efficient than median of 3.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)  
[Next] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)