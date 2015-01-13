I suggest to select a median of random log2(N) elements as a pivot while N is big.  

    if (N <= CUTOFF) j = lo + (hi - lo) / 2;     // middle element
    else {
        int L = ((int)(Math.log(N) / Log2) - 1) | 1;    // odd(log2(N))
        int[] index = new int[L];
        int D = (int)(N / L);       // Block size (= Distance)
        j = lo + StdRandom.uniform(D);
        for (i = 0; i < L; i++, j += D) index[i] = j;
        sortIndex(a, index, 0, L - 1);
        j = index[L >> 1];          // middle index
    }
Compare QuickLog2 to QuickX.   

    $ ./inspect QuickX QuickLog2
    N = 2000000
    QuickX sec. = 1.643
    QuickLog2 sec. = 1.521

    N = 4000000
    QuickX sec. = 3.528
    QuickLog2 sec. = 3.264

    N = 8000000
    QuickX sec. = 7.614
    QuickLog2 sec. = 7.178
QuickLog2 is a little faster than QuickX.  
The following list is histogram of left/(left+right)
in elements measured with qsort_log2() written in C
of my another project.
Left index is log2(n).  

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
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)