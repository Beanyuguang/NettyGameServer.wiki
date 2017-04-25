Welcome to the NettyGameServer wiki!
```flow
st=>start:Start
e=>end:End
op1=>operation:MyOperation
sub1=>subroutine:MySubroutine
cond=>condition:Yes Or No?
io=>inputoutput:catchSomething...
st->op1->cond
cond(yes)->io->e
cond(no)->sub1(right)->op1
```