## Scribble examples with choice
* Choice 1/4
```
choice at A {
  1() from A to B;
  3() from B to C;
  4() from C to A;
} or {
  2() from A to B;
  3() from A to C;
  5() from C to A;
}
```
* Choice 2/4
```
choice at A {
  1() from A to B; 
  3() from B to C;
  do Merge(A, C);
} or {
  2() from A to B;
  3() from B to C;
  do Merge(A, C);
}

global protocol Merge(role A, role C){
   4() from A to C;
}
```
* Choice 3/4
```
choice at A {
  1a() from A to B;
  2() from A to C;
  3() from B to C;
  4() from C to A;
} or {
  1b() from A to B;
  3() from B to C;
  4() from C to A;
}
```
=============Choice 4/4=================
```
choice at A {
1() from A to B;
2() from A to C;
} or {
3() from A to B;
}
```
==========Mergeability====================
``` 
choice at A {
  1() from A to B;
  2() from C to B;
} or {
  3() from A to D;
  4() from D to B;
}
```
```
choice at A {
  1() from A to B;
  2() from C to D;
} or {
  3() from A to B;
  4() from C to D;
}
```
```
choice at A {
  1() from A to C;
  2() from C to D;
} or {
  3() from A to B;
  2() from C to D;
}
```
```
choice at A {
  1() from A to C;
  2() from B to C;
} or {
  3() from A to B;
  4() from B to C;
}
```
## Scribble examples with recursion 

* Rec 1/4
```
rec X {
  choice at A {
    1() from A to B; 
    continue X;
    //2() from A to B;
  } or {
    3() from A to B;
} 
4() from A to B;
}
5() from A to B;
```
* Rec 2/4
```
rec X {
  choice at A {
    1() from A to B;
    continue X; 
  } or {
    1() from A to B;
  }
} 
```
* Rec 3/4
```
choice at A {
     rec X {
      1() from A to B;
      //1() from B to C;    
      continue X; 
  } 
} or {
   2() from A to B;
   2() from B to C;
 }
```
* Rec 4/4
```
choice at A {
  rec X {
    1() from A to B;
    //1() from B to C;    
    continue X; 
  } 
} or {
    2() from A to B;
   
} 2() from C to B;
```
* Fairness
``` rec X {
  choice at A {
   1() from A to B;
    continue X; 
} or {
    2() from A to B;
    2() from B to C;
  }
}
```
* Homework 
```
rec X {
  choice at A {
    1() from A to B; 
    2() from B to C;
    3() from C to B;
} or {
    4() from A to C;
    5() from C to B;
} 
continue X;} 
```