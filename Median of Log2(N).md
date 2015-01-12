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
Type the following command to make QuickLog2.java  

    $ sed s/Hole/Log2/g QuickHole.java > QuickLog2.java
    $ patch QuickLog2.java QuickLog2.diff
    $ javac -cp :. QuickLog2.java

Compare to QuickX of Robert Sedgewick and Kevin Wayne.   

    $ ./compare QuickX QuickLog2
    N = 2000000
    QuickX sec. = 1.643
    QuickLog2 sec. = 1.521

    N = 4000000
    QuickX sec. = 3.528
    QuickLog2 sec. = 3.264

    N = 8000000
    QuickX sec. = 7.614
    QuickLog2 sec. = 7.178
QuickLog2 may be faster than QuickX.
QuickX is a hybrid sort with insertion sort.
QuickInsert is a hybrid sorting of QuickLog2 and Insertion sort.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)