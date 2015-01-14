The following inspection was carried out on a virtual console launched
by Ctrl + Alt + F1~F6
before GUI login
on ubuntu 14.04LTS
with 16GiB RAM,
9MiB cache
and 8 core CPU.
Press Ctrl + Alt + F7 to return to GUI.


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

$ ./compare | tee result


    qsort(3)      usec = 939116   spread = 4438   0 % [949532] (948534) 944476 945973 945776 938186 937199 936439 935771 935069 936364 935906
    qsort_log2()  usec = 799279   spread = 1083   0 % [800080] 800981 801281 (802185) 798629 799689 798545 799215 798901 798842 798837 797866
    array_sort()  usec = 824734   spread = 437    0 % [824691] 824098 824663 824352 825167 825276 824957 824444 824429 825387 (825680) 824565

    qsort(3)      usec = 2008597  spread = 15876  1 % [2015422] 2013181 2012570 2014029 2028955 (2045960) 2033382 2013555 2001794 1987099 1990533 1990876
    qsort_log2()  usec = 1682087  spread = 1165   0 % [1681448] 1682152 1679832 1681638 1681866 (1684643) 1682318 1682470 1682267 1681216 1682673 1684442
    array_sort()  usec = 1738924  spread = 885    0 % [1739930] 1738905 1738761 1739073 1738574 (1740749) 1737790 1740562 1738099 1738257 1740258 1738957

    qsort(3)      usec = 4128751  spread = 16815  0 % [4161728] (4164348) 4160217 4160427 4120024 4124784 4124776 4120574 4119440 4119930 4116564 4120771
    qsort_log2()  usec = 3483272  spread = 11520  0 % [3487231] 3488337 3478889 3513680 (3518168) 3485263 3479961 3479683 3475875 3473447 3477111 3480471
    array_sort()  usec = 3623586  spread = 1648   0 % [3615940] 3625372 3622661 3621655 3624988 3624800 (3634188) 3622464 3621057 3624710 3625459 3622692
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Hybrid sorting](https://github.com/leorge/QuickJava/wiki/Hybrid-sorting)