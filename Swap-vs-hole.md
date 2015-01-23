Conventional quicksort uses swaps to exchange 2 elements by 3 copies.
I suggest to move greater or equal element and less element alternatively to decrease copies.
Its behavior is like to positive hole in the electric current.
And watch continuous equal elements to exclude partitioning.  

    private static void sort(Comparable[] a, int lo, int hi, int depth) { 
        if (hi <= lo) return;
        int j = lo + (depth++ < CUTOFF ? StdRandom.uniform(hi - lo + 1) : ((hi -  lo) >> 1));
        Comparable v = a[j];    // Save a pivot
        a[j] = a[hi];	        // dig a hole in the last element
        int	hole = hi;
        j = hi - 1;    // initialize for inner loop
        int k = -1;    // to exclude continuous equl elements from partitioning
        for (int i = lo; i < hole; i++) {
            if (a[i].compareTo(v) >= 0) {    // pick up equal elements
                a[hole] = a[i];
                hole = i;	// move a hole
                for (; j > hole; j--) {	// asymmetric serach
                    int    sign = a[j].compareTo(v);
                    if (sign < 0) {     // leave equal elements
                        a[hole] = a[j];
                        hole = j;
                        k = -1;         // reset
                    }
                    // watch continuous equal elements
                    else if (sign > 0) k = -1;    // reset
                    else if (k < 0) k = j;        // begin equal element
                }
            }
        }
        a[hole] = v;	// burry the hole
        sort(a, lo, hole - 1, depth);
        sort(a, (k < 0 ? hole : k) + 1, hi, depth);  // exclude continuous equal elements
    }
A few data problem is resolved by **asymmetric search**.
Search less element and watch continuous equal element
in inner loop
for the same data [n,n,n,...].
If inner loop pick up equal element,
every equal elements must be moved.
Search greater or equal element to pick up equal elements
in outer loop
for zigzag data [n,1,n,1,...].
When n is chosen as a pivot,
an element n searched forward in outer loop
and an element 1 searched backward in inner loop
are exchanged.
If equal elements are skipped in outer loop,
zigzag data would be a worst case.  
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