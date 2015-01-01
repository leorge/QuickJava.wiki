In conventional quicksort use swaps to exchange 2 elements by 3 copies.
But I think it is a waste of time.
I suggest to move greater or equal element and less element alternatively.
The behavior is like to positive hole in the electric current.
And watch continuous equal elements to exclude partitioning.  
The following procedure make the code from QuickRnd.java
with [QuickRnd2.diff](https://github.com/leorge/QuickJava/blob/master/QuickRnd2.diff).  

    $ sed s/Rnd/Rnd2/g QuickRnd.java > QuickRnd2.java
    $ patch QuickRnd2.java QuickRnd2.diff
