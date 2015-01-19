Conventional quicksort uses swaps to exchange 2 elements by 3 copies.
However, I think it is a waste of time.
I suggest to move greater or equal element and less element alternatively.
Its behavior is like to positive hole in the electric current.
And watch continuous equal elements to exclude partitioning.  

    private static void sort(Comparable[] a, int lo, int hi, int depth) { 
        if (hi <= lo) return;
        int j = lo + (depth++ < CUTOFF ? StdRandom.uniform(hi - lo + 1) : ((hi -  lo) >> 1));
        Comparable v = a[j];    // Save a pivot
        a[j] = a[hi];	        // dig a hole in the last element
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
                        k = -1;         // reset
                    }
                    else if (sign > 0) k = -1;    // reset
                    else if (k < 0) k = j;        // begin equal element
                }
            }
        }
        a[hole] = v;	// burry the hole
        sort(a, lo, hole - 1, depth);
        sort(a, (k < 0 ? hole : k) + 1, hi, depth);  // exclude continuous equal elements
    }
Asymmetric search is to resolve few data problem.
Search greater or equal element to catch up equal elements for zigzag data [n,1,n,1,...].
If skip equal elements, zigzag data would be a worst case.
Search less element to leave equal elements for the same data [n,n,n,...].
If catch up equal element, every equal elements must be moved.
Mutual complement of them prevent from a few data problem.  
Compare QuickHole to QuickRnd.  

    $ ./compare QuickRnd QuickHole
    N = 2000000
    QuickRnd sec. = 1.095
    QuickHole sec. = 1.005

    N = 4000000
    QuickRnd sec. = 2.607
    QuickHole sec. = 2.317

    N = 8000000
    QuickRnd sec. = 7.079
    QuickHole sec. = 6.509
QuickHole is faster than QuickRnd.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Shuffle vs random](https://github.com/leorge/QuickJava/wiki/Shuffle-vs-random)  
[Next] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)