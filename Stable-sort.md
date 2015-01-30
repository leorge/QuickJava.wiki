[**Writing now**]  
There is a way to make any sorting algorithm to be stable.
Make an array consist of index and object to sort.
Sort the whole array by object as a primary key with any sorting algorithm,
Then sort continuous equal elements by index.
Finally, restore objects to original array.  
I have made
[IdxObject](https://github.com/leorge/QuickJava/blob/master/IdxObject.java)
to try indexing.
This is not a stable sort.  

    $ ./compare IdxObject MergeX ArraysSort
    N = 2000000
    IdxObject sec. = 2.821
    MergeX sec. = 1.874
    Arrays sec. = 1.94

    N = 4000000
    IdxObject sec. = 6.247
    MergeX sec. = 4.133
    Arrays sec. = 4.099

    N = 8000000
    IdxObject sec. = 13.498
    MergeX sec. = 9.079
    Arrays sec. = 9.009
IdxObject is more expensive than MergeX.
Thus I get off this way.  
***
[Up] : [Home](https://github.com/leorge/QuickJava/wiki)  
[Prev] : [Inspection](https://github.com/leorge/QuickJava/wiki/Inspection)  
[Next] : 