[Writing now...]  
I suggest to select a median of random log2(N) elements as a pivot while N is big.  

    if (N < CUTOFF) j = lo + (hi - lo) / 2;     // middle element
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

Compare to QuickX written by Robert Sedgewick Kevin Wayne.   

    $ for N in 1000000 2000000 5000000; do echo $N
    > ./random.awk $N | tee tmp$$ | java -cp :. QuickX
    > java -cp :. QuickLog2 < tmp$$ ; echo ""; done
    1000000
    QuickX sec. = 0.737
    QuickLog2 sec. = 0.721
    
    2000000
    QuickX sec. = 1.627
    QuickLog2 sec. = 1.511
    
    5000000
    QuickX sec. = 4.983
    QuickLog2 sec. = 4.238
QuickLog2 is faster than QuickX.
QuickX use insertion sort when N <= CUTOFF(=40).
Therefore hybrid sorting will be more faster.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [QuickX killer](https://github.com/leorge/QuickJava/wiki/QuickX-killer)  
[Next] : [Merge sort](https://github.com/leorge/QuickJava/wiki/%EF%BC%AD%EF%BD%85%EF%BD%92%EF%BD%87%EF%BD%85-sort)