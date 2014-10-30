Some notes about converting C header file ([nodavesimple.h](https://github.com/o3o/dinodave/blob/master/c/nodavesimple.h)) to D module ([nodave.d](https://github.com/o3o/dinodave/blob/master/src/dinodave/nodave.d)).

## Pointer to char
Some functions have argument __char *__ (ex. DaveNewInterface).
To use __string__ argument, argument declaration should be changed to __const(char)*__

See [Forum: Using char* and c code](http://forum.dlang.org/thread/fmaipqpgjhmnvbpkwxxy@forum.dlang.org).

## NULL Constant
From [wiki](http://wiki.dlang.org/Converting_C_.h_Files_to_D_Modules):
> NULL and ((void*)0) should be replaced with null.