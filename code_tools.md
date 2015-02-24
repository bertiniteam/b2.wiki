##Coding tools for b2 development

b2 is being written in C++ and python, making use of a variety of libraries.  These are described below, along with other tools useful or necessary for development.

### C++
c++11 being the minimal standard, and desiring to make use of at least one c++14 feature (make_unique)

the following [programming idioms](https://en.wikipedia.org/wiki/Programming_idiom) should be used, where possible:

* [move-enabled classes](http://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)
* [copy-and-swap](https://stackoverflow.com/questions/3279543/what-is-the-copy-and-swap-idiom)
* do you have some suggestions?  [here](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms) is a list of examples.

additionally, all functions, members, and methods should be well-documented using [Doxygen](http://www.stack.nl/~dimitri/doxygen/)

[Here](https://stackoverflow.com/questions/4421706/operator-overloading/4421719#4421719) is a great SO post about operators.


### python
[isympy](http://www.sympy.org/en/index.html)  --  This library solves the problem of an interactive interface with a symbolic engine.

[csympi](https://github.com/sympy/csympy) -- A C++ library for using Sympy.  Potentially a good library to use.


### GMP/MPFR
'The' solution to long numbers.  We will specifically use the Boost.Multiprecision library

### Boost
Can enough positive things be said about this suite of libraries?  [boost.org](http://www.boost.org)
specific libraries we intend on using:

1. Multiprecision
2. Filesystem
3. Unit_test [tutorial](http://www.boost.org/doc/libs/1_43_0/libs/test/doc/html/tutorials/new-year-resolution.html) [docs (a little dated,but usable)](http://www.boost.org/doc/libs/1_34_1/libs/test/doc/components/test_tools/reference/index.html)
4. Python

### Eigen

A templated linear algebra library, [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) is capable of performing linear algebra with user-defined number types.  Their [documentation](http://eigen.tuxfamily.org/index.php?title=Main_Page#Documentation) has some nice tutorials and a quick-start guide.  The library is really easy to use!

[another tutorial](http://www.quantstart.com/articles/Eigen-Library-for-Matrix-Algebra-in-C)

[On using OpenMP](http://eigen.tuxfamily.org/dox/TopicMultiThreading.html)

[On extending the Eigen types](http://eigen.tuxfamily.org/dox/TopicCustomizingEigen.html)



### GitHub
The gracious host for this free project.

Two nice tutorials:

[Github](https://www.atlassian.com/git/tutorials/setting-up-a-repository)

[Branching](http://nvie.com/posts/a-successful-git-branching-model)

### SourceTree (optional)

[SourceTree](https://www.atlassian.com/software/sourcetree/overview) is a program from [Atlassian](https://www.atlassian.com/), one of many excellent GUI options for project flow.



### How-To:  Getting started with [Jenkins](http://jenkins-ci.org/) and b2 automated building and testing

The development pattern for B2 includes Unit Testing, frequent Git commits, automated building, and so on.  To be set up to develop, you need some tools.  This will guide you through the process.  If during the process, you encounter difficulty or this guide is lacking, please modify this guide as you see fit.

1. **Choose a machine**.

2. **Install Git**.  Ensure machine has Git installed, as well as Java, and any software dependencies.  For B2, you need [Boost](http://www.boost.org) (just install every Boost library).  You should probably install MPICH, as well.

3. **Create a Git repository**.  This can take its form in many ways.  Clone a repo from Github, Fork B2, create an empty directory and git init. 

4. **Create some minimally functional code**.  Make the repository you created buildable, via some pattern.  The author uses Autotools, so the build pattern is `autoreconf -vfi && ./configure && make`.  Your pattern may vary.  For B2 development, use Autotools.  Ensure that you are able to manually build the software in the repo with minimal interaction with the user.

5. **Get Jenkins**.  Install [Jenkins](http://jenkins-ci.org/). 

6. **Install plugins**.  For Jenkins, install the `xUnit test` plugin, and `git` plugin.  

7. **Correct $PATH**.  Add required paths to the `PATH` variable in Jenkins.  From Jenkins dashboard, go `Manage Jenkins ==> Configure System ==> Global Properties`, tick the `Environment variables` box, and `add` a key-value pair, the key being `PATH`, the value being `/path/you/want:/other/path/you/want:$PATH`.  This is so you can access more than the trivial set of commands located in the /usr/bin or standard location.  

7. **Add credentials**. Also in `Jenkins ==> Configure Jenkins ==> Global Properties`, add some sort of credentials to the Git plugin space.

8. **Create new job**.  Return to the Jenkins dashboard.  Create a `New Item`, and select `Freestyle Project`.  Choose a name.  Click `ok`.  **Add a description**

9. **Specify the repo**.  In the `GitHub project` field, add the local path to the repo you are building and testing.  For example, `file:///Volumes/harddrivename/Users/username/folder1/folder2/reponame/`  This can also be a genuine GitHub project URL, such as `http://www.github.com/danbates/b2`.  

10. **Specify the repo**.  In `Source Code Management`, select `Git`.  Specify the path to the repo.  May be the same as the URL above.

11. **Add some credentials**.  Click the `Add` button next to the `Credentials` field, put in the info, then select what you just added from the drop down menu.

12. **Choose when to build**.  To have Jenkins check for repo commits every x minutes, in `Build Triggers`, tick `Poll SCM`.  Then add a schedule to the `Schedule` field.  For example, every 15 minutes, all year, would be `H/15 * * * *`

13.  **Set up the build process**.  In `Build`, click `Add build step`.  Choose whatever is appropriate for your project.  For b2, it's probably a `Shell script`.  In the newly created box, put in the steps.  For example, you may chain commands together with `&&`, such as `autoreconf -vfi && ./configure && make`.  Jenkins will report the build a failure if any of the commands you put in fail for any reason.  In a few steps, we will test our build and inspect the console output

14.  **Add a test command**.  As part of the build process, for a shell script, you can run the testing executable(s) just built.  For example, `b2_class_test`.  Ideally, this test program uses Boost.UnitTest, and is therefore capable of producing xml output.  For such a Boost.UnitTest executable, add the options to the call `--log_format=XML --log_sink=results_classtest.xml --log_level=test_suite --report_level=no`.

15. **Add a post-build action**.  Choose `Publish xUnit test result report`.  Add a parse by selecting the 'Add' dropdown, and select `BoostTest-1.x`.  Then, list the names of the created reports from step 14.  From the example above, it would be `results_classtest.xml`.

16. **Set how many failures are acceptable**.  0 seems like a reasonable number for b2, as we are writing math software, not some game.

17. **Finish editing job**. Click the `Save` button.

18. **Test your build**.  After saving, you should have returned to the main page for the job you are creating.  Click `Build now`, to build.  Inspect the results, by clicking on the name of the test (if this is your first one, it should be #1).  On the left, click `Console Output`.  Does it look correct?  Did it build?  Did it run the test?  

19. **Edit your job** as necessary to get it the way you like.  

20. **Revise this guide** to reflect diversions you had to make to get going. The more details the better! 


### Compiling the b2 documentation

The Bertini 2 documentation is assembled using Doxygen.  All code (prototypes and classes) are expected to be commented using Doxygen, for the purpose of automatic documentation generation.  In addition, flow charts and other UML documents are expected to be inline with these comments.  

Here is a guide on how to prepare to build the documentation on your computer.  You should only need to do this if you are a developer.

1. Install [Doxygen](http://www.doxygen.org) on your computer.  (homebrew if you are on mac)

2. Install [PlantUML](http://plantuml.sourceforge.net) on your computer.  (homebrew if you are on mac)

3. Install [GraphViz](http://www.graphviz.org/) on your computer.  (homebrew if you are on mac)

4. Define an environment variable, `PLANTUML_JAR_PATH`, as the path to the directory _containing_ `plantuml.jar`.  Consider making this variable persistent if you will generate the documentation repeatedly across logins.

5. Move to the `doc` folder, probably at `b2/core/doc`.  

6. Run Doxygen, as `doxygen bertini.doxy.config`.

7. Inspect the generated documentation, which should show up at `b2/core/doc/generated_documentation/doc.bertini/`.   The root is named, of course, `index.html`. 

8. Update this set of instructions if your setup process varied. 

