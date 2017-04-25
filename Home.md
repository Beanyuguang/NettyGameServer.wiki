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
[流程图测试](http://63e15e41.wiz03.com/share/s/1zUlV10fDAuK2sMAa-3iNvLO1XzCLM1miA9i2NfhF401sd_Y)