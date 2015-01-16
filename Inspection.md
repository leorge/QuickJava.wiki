Inspect Java programs work correctly or not with a script
[inspect](https://github.com/leorge/QuickJava/blob/master/inspect).  

    $ ./inspect Quick3way QuickRnd QuickHole QuickLog2 QuickX DummySort ArraysSort
    Quick3way
    QuickRnd
    QuickHole
    QuickLog2
    QuickX
    DummySort unsorted!
    ArraysSort
DummySort doesn't sort,
and others work correctly.  

    $ ./random.awk | java -cp :. DummySort | xargs echo
    0 1 5 2 5 6 5

Get a baseline.  

    $ ./random.awk 1000000 | java -cp :. QuickLog2 | awk 'NF>1'
    QuickLog2 sec. = 0.747

Inspect sorted data.  

    $ seq -w 0 999999 > tmp$$    # get sequential data 000000..999999
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ | awk 'NF>1'; done
    Quick3way sec. = 0.885
    QuickRnd sec. = 0.409
    QuickHole sec. = 0.362
    QuickLog2 sec. = 0.371
    QuickX sec. = 0.27
    ArraysSort sec. = 0.03
Only Quick3way is slower than the baseline.
However it is not so wrong.  
Inspect sorted data in reverse.  

    $ seq -w 0 999999 | sort -r > tmp$$
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ | awk 'NF>1'; done
    Quick3way sec. = 0.877
    QuickRnd sec. = 0.388
    QuickHole sec. = 0.391
    QuickLog2 sec. = 0.374
    QuickX sec. = 0.437
    ArraysSort sec. = 0.064
Only Quick3way is slower than the baseline.
However it is not so wrong.  
Inspect same data.

    $ for i in `seq 0 999999`; do echo 123456; done > tmp$$
    $ wc tmp$$
    1000000 1000000 7000000 tmp26508
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ | awk 'NF>1'; done
    Quick3way sec. = 0.236
    QuickRnd sec. = 0.031
    QuickHole sec. = 0.035
    QuickLog2 sec. = 0.039
    QuickX sec. = 0.09
    ArraysSort sec. = 0.027
No problem.  
Inspect zigzag data.  

    $ for i in `seq 0 499999`; do echo 999999; echo 000000; done > tmp$$
    $ wc tmp$$
    1000000 1000000 7000000 tmp26508
    $ head -5 tmp$$
    999999
    000000
    999999
    000000
    999999
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ | awk 'NF>1'; done
    Quick3way sec. = 0.278
    QuickRnd sec. = 0.072
    QuickHole sec. = 0.14
    QuickLog2 sec. = 0.13
    QuickX sec. = 0.135
    ArraysSort sec. = 0.236
No problem.  
Inspect median-of-3 killer  

    $ echo 999999 > tmp$$
    $ seq -w 0 999998 >> tmp$$
    $ wc tmp$$
    1000000 1000000 7000000 tmp26508
    $ head -4 tmp$$
    999999
    000000
    000001
    000002
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ | awk 'NF>1'; done
    Quick3way sec. = 0.99
    QuickRnd sec. = 0.375
    QuickHole sec. = 0.392
    QuickLog2 sec. = 0.515
    QuickX sec. = 0.366
    ArraysSort sec. = 0.029
Only Quick3way is slower than the baseline.
However it is not so wrong.  
Inspect valley data.  

    $ seq -w 999999 -2 1 > tmp$$
    $ head -3 tmp$$
    999999
    999997
    999995
    $ tail -3 tmp$$
    000005
    000003
    000001
    $ seq -w 0 2 999998 >> tmp$$
    $ tail -3 tmp$$
    999994
    999996
    999998
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ 2>> err | awk 'NF>1'; done
    Quick3way sec. = 0.914
    QuickLog2 sec. = 0.566
    QuickX sec. = 0.479
    ArraysSort sec. = 0.141
    $ wc err
     2050  4106 75888 err
    $ uniq err
    Exception in thread "main" java.lang.StackOverflowError
            at QuickRnd.sort(QuickRnd.java:57)
            at QuickRnd.sort(QuickRnd.java:63)
    Exception in thread "main" java.lang.StackOverflowError
            at QuickHole.sort(QuickHole.java:75)
QuickRnd and QuickHole **crashed!**
Only Quick3way is slower than the baseline.
However it is not so wrong.  
[Kill QuickX](https://github.com/leorge/QuickJava/wiki/QuickX-killer) again.  

    $ ./KillQuickX.pl 1000000 > tmp$$
    $ rm err
    $ for a in Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort; do
    > java -cp :. $a < tmp$$ 2>> err | awk 'NF>1'; done
    Quick3way sec. = 0.972
    QuickRnd sec. = 0.582
    QuickHole sec. = 0.601
    QuickLog2 sec. = 0.756
    ArraysSort sec. = 0.545
    $ wc err
     1025  2053 32824 err
    $ uniq err
    Exception in thread "main" java.lang.StackOverflowError
            at QuickX.sort(QuickX.java:60)
            at QuickX.sort(QuickX.java:92)
QuickX **crashed** again!
Only Quick3way is slower than the baseline.
However it is not so wrong.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Arrays.sort](https://github.com/leorge/QuickJava/wiki/Arrays.sort)