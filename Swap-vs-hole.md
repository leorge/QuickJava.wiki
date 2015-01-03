In conventional quicksort uses swaps to exchange 2 elements by 3 copies.
But I think it is a waste of time.
I suggest to move greater or equal element and less element alternatively.
The behavior is like to positive hole in the electric current.
And watch continuous equal elements to exclude partitioning.  

    private static void sort(Comparable[] a, int lo, int hi, int depth) { 
        if (hi <= lo) return;
        int j = lo + (depth++ < CUTOFF ? StdRandom.uniform(hi - lo + 1) : ((hi -  lo) / 2));
        Comparable v = a[j];	// Save a pivot
        a[j] = a[hi];			// dig a hole

        int	hole = hi;
        j = hi - 1;
        int k = -1;	// to exclude continuous equl elements from partitioning
        for (int i = lo; i < hole; i++) {
            if (a[i].compareTo(v) >= 0) {
                a[hole] = a[i];
                hole = i;	// move a hole
                for (; j > hole; j--) {	// asymmetric serach
                    int    sign = a[j].compareTo(v);
                    if (sign < 0) {
                        a[hole] = a[j];
                        hole = j;
                        k = -1;		// reset
                    }
                    else if (sign > 0) k = -1;	// reset
                    else if (k < 0) k = j;		// start equal element
                }
            }
        }
        a[hole] = v;	// burry the hole
        sort(a, lo, hole - 1, depth);
        sort(a, (k < 0 ? hole : k) + 1, hi, depth);
    }
The following procedure make the code from
[QuickRnd.java](https://github.com/leorge/QuickJava/wiki/Shuffle-vs-random).
with [QuickHole.diff](https://github.com/leorge/QuickJava/blob/master/QuickHole.diff).  

    $ sed s/Rnd/Hole/g QuickRnd.java > QuickHole.java
    $ patch QuickHole.java QuickHole.diff
    $ javac QuickHole.java
    $ ./random.awk | java -cp :. QuickHole
    QuickHole sec. = 0.011
Compare them.  

    $ for N in 100000 200000 500000 1000000 2000000 5000000; do
    > ./random.awk $N | tee tmp$$ |
    > java -cp :. QuickRnd; java -cp :. QuickHole < tmp$$; echo ""; done
    QuickRnd sec. = 0.118
    QuickHole sec. = 0.217

    QuickRnd sec. = 0.202
    QuickHole sec. = 0.253

    QuickRnd sec. = 0.512
    QuickHole sec. = 0.549

    QuickRnd sec. = 1.095
    QuickHole sec. = 1.005

    QuickRnd sec. = 2.607
    QuickHole sec. = 2.317

    QuickRnd sec. = 7.079
    QuickHole sec. = 6.509
If N >= 1,000,000 then QuickHole is faster than QuickRnd.
I guess that QuickHole is more efficient than QuicRnd.
But I wonder why QuickRnd is faster while N < 1,000,000.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Shuffle vs random](https://github.com/leorge/QuickJava/wiki/Shuffle-vs-random)  
[Next] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)