I think StdRandom.shuffle is expensive because of O(N).
It calls StdRandom.Uniform N times.
I suggest to select a pivot with StdRandom.uniform until recursion depth reached to 5.
Thus, StdRandom.uniform is called 31 (=1+2+4+8+16) times.  
How to:  
1. Confirm Shuffle in [Quick3way.java](http://algs4.cs.princeton.edu/23quicksort/Quick3way.java)  

    $ grep -n shuffle Quick3way.java
    44:        StdRandom.shuffle(a);

2. Patch it to output elapsed time.  

