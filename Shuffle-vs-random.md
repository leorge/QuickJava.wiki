[Robert Sedgewick](http://www.cs.princeton.edu/~rs/)
said shuffling works good in a lecture of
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

    $ for N in 2000000 4000000 8000000; do echo "N =" $N
    > ./random.awk $N | tee tmp$$ | java -cp :. Quick3way
    > java -cp :. QuickRnd < tmp$$; echo ""; done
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