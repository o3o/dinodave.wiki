## Introduction
All the pre-compiled libraries are into `lib` directory. 
In the following a tutorial to create these libraries from scratch.

## Import library
As described in [Stack Overflow: How does the Import Library work?](http://stackoverflow.com/questions/3573475/how-does-the-import-library-work-details#3573527)
> Linking to a DLL file can occur implicitly compile at link time, or explicitly at run time. Either way, the DLL ends up loaded into the processes memory space, and all of its exported entry points are available to the application.
...
If linked implicitly when the program is built, then stubs for each DLL export used by the program get linked in to the program from an import library, and those stubs get updated as the EXE and the DLL are loaded when the process launches. (Yes, I've simplified more than a little here...)
...
Those stubs need to come from somewhere, and in the Microsoft tool chain they come from a special form of .LIB file called an import library. 

So we need an _import library_ for `libnodave.dll`;  it provides the stubs that hook up to the DLL at runtime.

## Create import library and compile
As described in the excellent [Adam Ruppe book](https://www.packtpub.com/application-development/d-cookbook), the procedure is:

* 1. Download libnodave from [here](http://sourceforge.net/projects/libnodave/)
* 2. Create a `libnodave.lib` import library  from a `libnodave.dll`
```sh
$implib /s libnodave.lib libnodave.dll
```
* 3. Add `libnodave.lib` to dmd compiler
```sh
$ dmd  *.d libnodave.lib -ofmyprg.exe
```

## References
* [LIBNODAVE, a free library to communicate to Siemens S7 PLCs](https://github.com/netdata/libnodave)
* [implib tool](http://ftp.digitalmars.com/bup.zip)
* [implib help](http://www.digitalmars.com/ctg/implib.html)