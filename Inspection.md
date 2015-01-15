Inspect Java programs with a script
[inspect](https://github.com/leorge/QuickJava/blob/master/inspect).  

    $ ./inspect Quick3way QuickRnd QuickHole QuickLog2 QuickX ArraysSort DummySort
    Quick3way
    QuickRnd
    QuickHole
    QuickLog2
    QuickX
    ArraysSort
    DummySort unsorted!
DummySort don't sort.  

    $ ./random.awk | java -cp :. DummySort | xargs echo
    0 1 5 2 5 6 5

***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Arrays.sort](https://github.com/leorge/QuickJava/wiki/Arrays.sort)