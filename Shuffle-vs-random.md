[Robert Sedgewick](http://www.cs.princeton.edu/~rs/)
said shuffling works good in a lecture of
[quicksort](http://algs4.cs.princeton.edu/23quicksort/).
Therefore, I think
[StdRandom](http://introcs.cs.princeton.edu/java/stdlib/StdRandom.java.html).shuffle
is expensive because of O(N).
It calls StdRandom.Uniform N times.
I suggest to select a random pivot until recursive depth is reached to 5.
Thus, StdRandom.uniform is called up to 31 (=1+2+4+8+16) times.  

Confirm "shuffle" in Quick3way.java.  

    $ grep -n shuffle Quick3way.java
    44:        StdRandom.shuffle(a);
Inspect it with
[random data](https://github.com/leorge/QuickJava/blob/master/random.awk).  

    $ ./random.awk | java -cp :. Quick3way
    2
    2
    3
    5
    5
    6
    6
    Quick3way sec. = 0.001
The following code is a pivot selection in QuickRnd.java.
Pivot is a random or middle element.  

    Comparable v = a[lo + (depth++ < CUTOFF ? StdRandom.uniform(hi - lo + 1) : ((hi -  lo) >> 1))];
Compare QuickRnd to Quick3way with a shell script
[inspect](https://github.com/leorge/QuickJava/blob/master/inspect).  

    $ ./inspect Quick3way QuickRnd
    N = 2000000
    Quick3way sec. = 4.309
    QuickRnd sec. = 2.604

    N = 4000000
    Quick3way sec. = 8.536
    QuickRnd sec. = 7.318

    N = 8000000
    Quick3way sec. = 22.988
    QuickRnd sec. = 13.26
QuickRnd is faster than Quick3way.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Next] : [Swap vs hole](https://github.com/leorge/QuickJava/wiki/Swap-vs-hole)