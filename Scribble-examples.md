## Scribble examples with recursion 

* ======Rec 1/4=========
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
* ======Rec 2/4=========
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
* ======Rec 3/4=========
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
* ======Rec 4/4=========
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
*==== Fairness======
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