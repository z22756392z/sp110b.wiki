do while
```c
void DOWHILE(){
  int whileBegin = nextLabel();
  emit("(L%d)\n", whileBegin);
  skip("do");
  STMT();
  if(isNext("while")){
    skip("while");
    skip("(");
    int e = E();
    emit("if T%d goto L%d\n", e,whileBegin);
    skip(")");
    skip(";");
  }
  
  else{
    emit("Error");
    assert(0);
  }
}
```
test
```c
s=0;
i=1;
do {
  s = s + i;
  i = i + 1;
} while (i <= 10);

```
```
s=0;
i=1;
do {
  s = s + i;
  i = i + 1;
} while (i <= 10);

========== lex ==============
token=s
token==
token=0
token=;
token=i
token==
token=1
token=;
token=do
token={
token=s
token==
token=s
token=+
token=i
token=;
token=i
token==
token=i
token=+
token=1
token=;
token=}
token=while
token=(
token=i
token=<=
token=10
token=)
token=;
========== dump ==============
0:s
1:=
2:0
3:;
4:i
5:=
6:1
7:;
8:do
9:{
10:s
11:=
12:s
13:+
14:i
15:;
16:i
17:=
18:i
19:+
20:1
21:;
22:}
23:while
24:(
25:i
26:<=
27:10
28:)
29:;
============ parse =============
123
t0 = 0
s = t0
123
t1 = 1
i = t1
(L0)
123
t2 = s
t3 = i
t4 = t2 + t3
s = t4
123
t5 = i
t6 = 1
t7 = t5 + t6
i = t7
t8 = i
t9 = 10
t10 = t8 <= t9
if T10 goto L0
```