Welcome to the SimpleSearch wiki!  ![Build Status](https://travis-ci.org/pottsdl/SimpleSearch.svg?branch=master)

I composed this work when asked to write a simple file indexing utility program the way I would expect a professionally written program.

I took this to cover performing things like, memory check analysis, unit testing, source lines of code (SLoC) count, and code coverage.

For this I used either open source, or at least widely available tools on Linux systems.

* Memory Check is using [Valgrind](http://valgrind.org/).
* Static analysis checks using [cppcheck](http://cppcheck.sourceforge.net/).
* Code documentation via comments using [Doxygen](http://www.doxygen.org/).
* Unit Testing is using the [Unity C-based unit testing framework](http://www.throwtheswitch.org/unity).
* SLOC is using the [sloccount](http://www.dwheeler.com/sloccount/) tool.
* And Code Coverage is using the built-in 'gcc' coverage tracking option, with open source '[lcov](http://ltp.sourceforge.net/coverage/lcov.php)' project which generates nice HTML output and reports from the coverage data.

And originally I tracked all my work on the project in a local [Git](https://git-scm.com/) repository.

Additionally, to get a feel for the work, and frequency of check-ins, I used the tool [gitstats](http://gitstats.sourceforge.net/) to plot out my workflow and get an idea of the number of commits, etc.

I'm sharing in the hopes that it gives others an idea of what all aspects there can be to a software project beyond **_just writing code_**.  And hopefully to give at least a basic idea, and working example, of using these tools.


Examples of the output from these tools, for this project are at this project's
[GitHub Project Page](http://pottsdl.github.io/SimpleSearch)
