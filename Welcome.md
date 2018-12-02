Welcome to the libplctag wiki!
============

This library support communications between various types of PLCs (currently all from Rockwell/Allen-Bradley) and PC or PC-like systems.  The library works under Linux on various platforms (x86, x86-64, ARM) and Windows (x86 and x86-64).   It has been known to run on macOS with a bit of effort and on OpenWRT.

Please look over the examples in the _src/examples_ directory in the repository for C code demonstrating many of the library's features.   For other languages there are user-contributed wrappers for C++ and Python as well as an officially supported Java wrapper.   Outside the GitHub repo, there are user-contributed wrappers for [C#](https://www.mesta-automation.com/how-to-communicate-to-an-allen-bradley-plc-with-c-and-libplctag-ethernet-ip-library/), [C# on Nuget](https://github.com/Corsinvest/cv4ab-api-dotnet) and Object Pascal.

Useful pages:
* [API](https://github.com/kyle-github/libplctag/wiki/API)
* [History](https://github.com/kyle-github/libplctag/wiki/History)


WARNING - DISCLAIMER
====================

Note: **PLCs control many kinds of equipment and loss of property, production
or even life can happen if mistakes in programming or access are
made.  Always use caution when accessing or programming PLCs!**

We make no claims or warrants about the suitability of this code for
any purpose.

Be careful!

Have fun and let us know if this library is useful to you.  Please send test
cases if you run into bugs.  As PLC hardware is fairly expensive, we may not
be able to test out your test scenarios.  If possible, please send patches.
We do not ask that you transfer copyright over to us, but we do ask that you
make any submitted patches under the same LGPL license we use.  We will not
take any patches under the GPL license or licenses that are incompatible with the 
LGPL.

We have a forum set up on Google here: [libplctag forum](https://groups.google.com/forum/#!forum/libplctag)

Thanks for looking at the library!
