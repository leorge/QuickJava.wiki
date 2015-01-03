[Robert Sedgewick](http://www.cs.princeton.edu/~rs/)
said shuffling works good in lecture of
[quicksort](http://algs4.cs.princeton.edu/23quicksort/).
But, I think [StdRandom](http://introcs.cs.princeton.edu/java/stdlib/StdRandom.java.html)
.shuffle is expensive because of O(N).
It calls StdRandom.Uniform N times.
I suggest to select a random pivot until recursive depth is reached to 5.
Thus, StdRandom.uniform is called up to 31 (=1+2+4+8+16) times.  

Confirm "shuffle" in Quick3way.java.  

    $ wget http://algs4.cs.princeton.edu/23quicksort/Quick3way.java
    $ grep -n shuffle Quick3way.java
    44:        StdRandom.shuffle(a);
Compile it.  

    $ javac Quick3way.java
Ignore warnings.
But, if errors are encountered then
[download and unjar a library](https://github.com/leorge/QuickJava/wiki).  
Confirm behavior with
[random data](https://github.com/leorge/QuickJava/blob/master/random.awk).  

    $ ./random.awk | java -cp :. Quick3way
    2
    2
    3
    5
    5
    6
    6
Patch the source code
with [Quick3way.diff](https://github.com/leorge/QuickJava/blob/master/Quick3way.diff)
to output elapsed time.  

    $ patch Quick3way.java Quick3way.diff
    $ javac Quick3way.java
    $ ./random.awk | java -cp :. Quick3way
    Quick3way sec. = 0.002
Make a program to use a random pivot.  

    $ sed s/3way/Rnd/g Quick3way.java > QuickRnd.java
Patch the source code
with [QuickRnd.diff](https://github.com/leorge/QuickJava/blob/master/QuickRnd.diff)  

    $ patch QuickRnd.java QuickRnd.diff
The following code is a pivot selection.
Pivot is a random or middle element.  

    Comparable v = a[lo + (depth++ < CUTOFF ? StdRandom.uniform(hi - lo + 1) : ((hi -  lo) >> 1))];
Compile and launch it.  

    $ javac QuickRnd.java
    $ ./random.awk | java -cp :. QuickRnd
    QuickRnd sec. = 0.002
Compare them.  

    $ for N in 200000 400000 600000 800000 1000000; do
    > ./random.awk $N | tee tmp$$ | java -cp :. Quick3way;
    > java -cp :. QuickRnd < tmp$$; echo ""; done
    Quick3way sec. = 0.346
    QuickRnd sec. = 0.203

    Quick3way sec. = 0.65
    QuickRnd sec. = 0.419

    Quick3way sec. = 0.998
    QuickRnd sec. = 0.676

    Quick3way sec. = 1.241
    QuickRnd sec. = 0.891

    Quick3way sec. = 1.715
    QuickRnd sec. = 1.168
QuickRnd is faster than Quick3way.  
***
[Prev] : [Shuffle vs random](https://github.com/leorge/QuickJava/wiki/Shuffle-vs-random)  
[Next] : [Swap vs hole](https://github.com/leorge/QuickJava/wiki/Swap-vs-hole)