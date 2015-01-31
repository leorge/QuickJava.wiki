There is a way to make any sorting algorithm to be stable.
Make an array consist of index and object to sort.
Sort the whole array.
Then, sort continuous equal elements by index.
Finally, restore objects to original array.  
I have made
[IdxObject](https://github.com/leorge/QuickJava/blob/master/IdxObject.java)
to try indexing as a first step
that uses QuickLog2.sort() as a sorting algorithm,
and that is not a stable sort.  

    $ ./compare IdxObject MergeX ArraysSort
    N = 2000000
    IdxObject sec. = 2.412
    MergeX sec. = 1.877
    Arrays sec. = 1.963
    
    N = 4000000
    IdxObject sec. = 5.401
    MergeX sec. = 4.211
    Arrays sec. = 4.131
    
    N = 8000000
    IdxObject sec. = 12.225
    MergeX sec. = 9.085
    Arrays sec. = 8.817
IdxObject is slower than MergeX.
Thus I get off this way.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Arrays.sort](https://github.com/leorge/QuickJava/wiki/Arrays.sort)  
[Next] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)  