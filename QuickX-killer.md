Download **[QuickX.java](http://algs4.cs.princeton.edu/23quicksort/QuickX.java)**
that is an optimized version of quicksort
written in java
by Robert Sedgewick and Kevin Wayne.

    $ wget http://algs4.cs.princeton.edu/23quicksort/QuickX.java
Compile and confirm.
Ignore warnings.  

    $ javac -cp :. QuickX.java
    $ ./random.awk | java -cp :. QuickX | xargs echo
    0 1 2 2 6 6 6
Patch to output elapsed time.  

    $ patch QuickX.java QuickX.diff
    $ javac -cp :. QuickX.java
    $ ./random.awk 10000 | java -cp :. QuickX
    QuickX sec. = 0.05
Test with killer data.  

    $ for N in 10000 20000 30000 40000; do
    > ./KillQuickX.pl $N | java -cp :. QuickX ; done
    QuickX sec. = 0.15
    QuickX sec. = 0.439
    QuickX sec. = 0.814
    Exception in thread "main" java.lang.StackOverflowError
            at QuickX.sort(QuickX.java:59)
            at QuickX.sort(QuickX.java:91)
            at QuickX.sort(QuickX.java:91)
            at QuickX.sort(QuickX.java:91)
                        :
                        :
**Crashed!**  
Test with random data.  

    $ for N in 10000 20000 30000 40000; do
    > ./random.awk $N | java -cp :. QuickX ; done
    QuickX sec. = 0.046
    QuickX sec. = 0.098
    QuickX sec. = 0.105
    QuickX sec. = 0.107
This means that KillQuickX.pl generates bad data for QuickX.  
Confirm error statement.

    $ grep -n sort.a QuickX.java 
    37:        sort(a, 0, a.length - 1);
    91:        sort(a, lo, j);
    92:        sort(a, i, hi);
    157:        QuickX.sort(a);
This mean that depth of recursive call has exceeded limit of stack.  
Confirm the behavior by
[QuickX.pl](https://github.com/leorge/QuickJava/blob/master/QuickX.pl).  

    $ ./KillQuickX.pl 64 | xargs ./QuickX.pl
    pivot 61 is at 63 in (62,..,63,......,64,..,58,53,08,61) N = 64
    pivot 57 is at 59 in (58,..,59,......,60,..,54,50,55,57) N = 60
    pivot 53 is at 55 in (54,..,55,......,56,..,50,46,01,53) N = 56
    pivot 49 is at 51 in (50,..,51,......,52,..,46,38,47,49) N = 52
    pivot 45 is at 47 in (46,..,47,......,48,..,42,38,02,45) N = 48
    pivot 41 is at 43 in (42,..,43,......,44,..,40,38,03,41) N = 44
    pivot 39 is at 39 in (40,..,19,..,39) N = 40
    pivot 37 is at 37 in (38,..,18,..,37) N = 38
    pivot 35 is at 35 in (36,..,17,..,35) N = 36
    pivot 33 is at 33 in (34,..,16,..,33) N = 34
    pivot 31 is at 31 in (32,..,15,..,31) N = 32
    pivot 29 is at 29 in (30,..,14,..,29) N = 30
    pivot 27 is at 27 in (28,..,13,..,27) N = 28
    pivot 25 is at 25 in (26,..,12,..,25) N = 26
    pivot 23 is at 23 in (24,..,11,..,23) N = 24
    pivot 21 is at 21 in (22,..,10,..,21) N = 22
    pivot 19 is at 19 in (20,..,09,..,19) N = 20
    pivot 17 is at 17 in (18,..,08,..,17) N = 18
    pivot 15 is at 15 in (16,..,01,..,15) N = 16
    pivot 13 is at 13 in (14,..,02,..,13) N = 14
    pivot 11 is at 11 in (12,..,03,..,11) N = 12
    pivot 09 is at 9 in (10,..,04,..,09) N = 10
    insertion sort (08 07 06 05 04 03 02 01)
    insertion sort (44 43 42)
    insertion sort (48 47 46)
    insertion sort (52 51 50)
    insertion sort (56 55 54)
    insertion sort (60 59 58)
    insertion sort (64 63 62)
    01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64
The following code selects a pivot if N > 40 in QuickX.java.  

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
[KillerQuickX.pl](https://github.com/leorge/QuickJava/blob/master/KillQuickX.pl)
put largest 4 elements n-2, n-1, n, n-3 at lo, lo+eps, hi-eps, hi in array.
So, QuickX divides array to n-4, 1 and 3 elements.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Swap vs hole](https://github.com/leorge/QuickJava/wiki/Swap-vs-hole)  
[Next] : [Median of Log2(N)](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))