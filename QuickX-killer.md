[QuickX.java](http://algs4.cs.princeton.edu/23quicksort/QuickX.java)
is an optimized version of quicksort
written in java
by Robert Sedgewick and Kevin Wayne.  
The following code selects a pivot while N > 40.  

    // use Tukey ninther as partitioning element
    else  {
        int eps = N/8;
        int mid = lo + N/2;
        int m1 = median3(a, lo, lo + eps, lo + eps + eps);
        int m2 = median3(a, mid - eps, mid, mid + eps);
        int m3 = median3(a, hi - eps - eps, hi - eps, hi); 
        int ninther = median3(a, m1, m2, m3);
        exch(a, ninther, lo);
    }
It chooses a pivot from fixed position in an array.
Therefore, it is possible to make a worst data.
[KillerQuickX.pl](https://github.com/leorge/QuickJava/blob/master/KillQuickX.pl)
put largest 4 elements n-3, n-2, n-1, n-4 at lo, lo+eps, hi-eps, hi in an array.
Thus, QuickX chooses n-3 as m1, n-4 as m3, and m2 is less than n-4,
then m3(=n-4) is chosen as ninther.
As a result,
an array is divided to 3 greater elements(n-1, n-2, n-3) and a pivot(n-4) and others.
This data make space complexity of QuickX in stack to O(N)
and time complexity to O(N^2).  

    $ for N in 10000 20000 30000 40000; do
    > ./KillQuickX.pl $N | java -cp :. QuickX 2> tmp$$; done |
    > awk 'NF>1'; head tmp$$
    QuickX sec. = 0.15
    QuickX sec. = 0.439
    QuickX sec. = 0.814
    Exception in thread "main" java.lang.StackOverflowError
            at QuickX.sort(QuickX.java:60)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
            at QuickX.sort(QuickX.java:92)
**Crashed!**  
Confirm line 92 in QuickX.java.  

    $ nl -b a QuickX.java | grep 92
        92         sort(a, lo, j);
This mean that depth of recursive call has exceeded limit of stack.  
Confirm the behavior of pivot choice by
[QuickX.pl](https://github.com/leorge/QuickJava/blob/master/QuickX.pl).  

    $ ./KillQuickX.pl 64 | xargs ./QuickX.pl
    pivot 60 is at 63 in (61,..,62,......,63,..,57,52,07,60) N = 64
    pivot 56 is at 59 in (57,..,58,......,59,..,53,49,54,56) N = 60
    pivot 52 is at 55 in (53,..,54,......,55,..,49,45,00,52) N = 56
    pivot 48 is at 51 in (49,..,50,......,51,..,45,37,46,48) N = 52
    pivot 44 is at 47 in (45,..,46,......,47,..,41,37,01,44) N = 48
    pivot 40 is at 43 in (41,..,42,......,43,..,39,37,02,40) N = 44
    pivot 38 is at 39 in (39,..,18,..,38) N = 40
    pivot 36 is at 37 in (37,..,17,..,36) N = 38
    pivot 34 is at 35 in (35,..,16,..,34) N = 36
    pivot 32 is at 33 in (33,..,15,..,32) N = 34
    pivot 30 is at 31 in (31,..,14,..,30) N = 32
    pivot 28 is at 29 in (29,..,13,..,28) N = 30
    pivot 26 is at 27 in (27,..,12,..,26) N = 28
    pivot 24 is at 25 in (25,..,11,..,24) N = 26
    pivot 22 is at 23 in (23,..,10,..,22) N = 24
    pivot 20 is at 21 in (21,..,09,..,20) N = 22
    pivot 18 is at 19 in (19,..,08,..,18) N = 20
    pivot 16 is at 17 in (17,..,07,..,16) N = 18
    pivot 14 is at 15 in (15,..,00,..,14) N = 16
    pivot 12 is at 13 in (13,..,01,..,12) N = 14
    pivot 10 is at 11 in (11,..,02,..,10) N = 12
    pivot 08 is at 9 in (09,..,03,..,08) N = 10
    insertion sort (07 06 05 04 03 02 01 00)
    insertion sort (43 42 41)
    insertion sort (47 46 45)
    insertion sort (51 50 49)
    insertion sort (55 54 53)
    insertion sort (59 58 57)
    insertion sort (63 62 61)
    00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63
4 elements are decreased While N>40.
It means that depth of stack is required about N/4.
Therefore, if N is very large, depth of stack exceeds the limit.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Swap vs hole](https://github.com/leorge/QuickJava/wiki/Swap-vs-hole)  
[Next] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))