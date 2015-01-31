Arrays.sort is a Java library,
and is evaluated by the following code
like other Java applications in this project.  

    public static void main(String[] args) {
        String[] a = StdIn.readAllStrings();
        Stopwatch timer = new Stopwatch();
        java.util.Arrays.sort(a);
        double elapsedTime = timer.elapsedTime();
        show(a);
        if (isSorted(a)) StdOut.println("Arrays.Sort sec. = " + elapsedTime);
    }
The following inspection was carried out on a virtual console launched
by Ctrl + Alt + F1~F6
before GUI login
on ubuntu 14.04LTS
with 16GiB RAM,
9MiB cache
and 8 core CPU
to get accurate time.
Press Ctrl + Alt + F7 to return to GUI.

    $ ./compare MergeX ArraysSort QuickX QuickLog2
    N = 2000000
    MergeX sec. = 1.586
    Arrays.sort sec. = 1.673
    QuickX sec. = 1.438
    QuickLog2 sec. = 1.324

    N = 4000000
    MergeX sec. = 3.503
    Arrays.sort sec. = 3.493
    QuickX sec. = 3.269
    QuickLog2 sec. = 2.937

    N = 8000000
    MergeX sec. = 7.743
    Arrays.sort sec. = 7.491
    QuickX sec. = 7.05
    QuickLog2 sec. = 6.236
**Arrays.sort** is slower than
[**QuickX**](http://algs4.cs.princeton.edu/23quicksort/QuickX.java.html)
written by [Robert Sedgewick](http://www.cs.princeton.edu/~rs)
and [Kevin Wayne](http://www.cs.princeton.edu/~wayne).
[**QuickLog2**](https://github.com/leorge/QuickJava/wiki/Median-of-Log2(N))
is the fastest.
However, Arrays.sort() is a stable sort.
Quicksort is not stable.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)  
[Next] : [Stable sort](https://github.com/leorge/QuickJava/wiki/Stable-sort)