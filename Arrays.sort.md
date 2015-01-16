Arrays.sort is a Java library,
and evaluated by the following code.  

    public static void main(String[] args) {
        String[] a = StdIn.readAllStrings();
        Stopwatch when = new Stopwatch();
        java.util.Arrays.sort(a);
        double elapsedTime = when.elapsedTime();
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
**Arrays.sort is slower** than
[QuickX](http://algs4.cs.princeton.edu/23quicksort/QuickX.java.html)
written by [Robert Sedgewick](http://www.cs.princeton.edu/~rs)
and [Kevin Wayne](http://www.cs.princeton.edu/~wayne).  
QuickLog2 is the fastest.  
The following result is gotten in my another C project.  

    $ for N in 2000000 4000000 8000000; do src/random.awk $N | Release/Sort -N $N -2; done
    qsort(3)      usec = 960212   spread = 2010  0 % [966389] (964886) 960301 958066 957836 964565 959944 961624 960747 961244 958524 959270
    qsort_log2()  usec = 822440   spread = 885   0 % [822780] 822746 822492 823074 822933 822243 822333 820694 (823798) 823643 822999 821238
    
    qsort(3)      usec = 1979054  spread = 1662  0 % [1993248] 1977729 1978009 (1986405) 1978131 1979191 1982436 1977845 1977590 1980952 1980412 1978247
    qsort_log2()  usec = 1681158  spread = 2317  0 % [1684802] 1684145 (1685134) 1678404 1681773 1681939 1677496 1679737 1679302 1681682 1683221 1683883
    
    qsort(3)      usec = 4140936  spread = 6631  0 % [4192663] 4158512 4137140 4140828 4136387 4137586 4137140 4141013 (4160040) 4143829 4136809 4140113
    qsort_log2()  usec = 3488274  spread = 4311  0 % [3492005] 3478635 3485809 3489288 3486579 3493202 3492207 3489512 (3493617) 3490291 3491672 3485543  
qsort(3) calls GNU C library.
C programs are faster than Java programs.
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/inspection)