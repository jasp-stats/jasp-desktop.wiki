# Ideas for Google Summer of Code 2018

These are some of the ideas compiled by the JASP developers. The projects range from testing code to implementing statistical analyses in R. There are primarily 3 languages used in the projects - C++, Javascript and R. Most of the projects require only one of the languages.

Please note that this list does not include all the possible projects; new and interesting ideas are always welcome.

**If you are looking to get started with JASP development**, please go over the development documents mentioned in our [GitHub page](https://github.com/jasp-stats/jasp-desktop/). 

## Tests for core JASP
The main framework of JASP does not have enough unit tests. The JASP-Tests sub-project has a few tests that have not been maintained for a long time. This project involves writing a few tests for some of the core functionality using the [QTestLib framework](https://doc.qt.io/archives/qt-4.8/qtestlib-manual.html) (You are welcome to explore and set up the [googletest](https://github.com/google/googletest) framework)

**Difficulty** - 7/10

**Deliverables** - Due to the limited coding period, we feel that a good starting point would be to write the tests for the various importers used in JASP: csv, sav, jasp importers; test for OSF login.

**Necessary knowledge** - good familiarity with C++, familiarity with QT framework and QTestLib framework.

**Potential mentor(s)** - Bruno Boutin, Akash Raj

**Recommendations** - This is a rather large project, so a good proposal would contain the functionality that will be tested - this would involve going through the code base and identifying some of the major parts to be tested.


## Testing Statistical Analyses

Many of the JASP analyses in 'Common' module have unit tests. This project involves writing unit tests for the other modules 'Summary stats', 'Network'. We use the R package [testthat](https://github.com/r-lib/testthat) for implementing tests. Note that for certain analyses, the testing is not straight forward (they might use some sort of randomization). An added advantage of this task is that you will gain insight of various statistical analyses.

**Difficulty** - 8/10

**Deliverables** - Improved testing for analyses

**Necessary knowledge** - A good understanding of R language. Knowledge of the analyses is an added advantage (if not, resources will be provided)

**Potential mentor(s)** - Don

**Recommendations** - Many analyses already [have unit tests](https://github.com/jasp-stats/jasp-desktop/tree/development/JASP-Tests/R/tests/testthat). We recommend that you take a look at this to get a basic understanding. A good point to start is to write tests for the Summary stats module. These are straight forward. A good proposal will include the ways to tackle analyses that involve sampling.

## QML for UI elements

JASP recently moved to Qt 5.10 (deprecated WebKit is replaced with WebEngine and to use the flexibility of QML). This project involves converting the existing Qt ui forms in the 'Common module' to QML. The main goal of this project will be to create generalized ui components (for example, a container to show the available fields, a container for table elements, Bayes factor group box, etc.) This feature will eventually help enthusiasts to re-use the generalized ui elements in creating new analysis forms.

**Difficulty** - 7/10

**Deliverables** - QML (ui containers) for standard components.

**Necessary knowledge** - A good understanding of C++. Knowledge of Qt is required ([QML](https://doc.qt.io/qt-5/qmlapplications.html) knowledge is a plus).

**Potential mentor(s)** - Bruno, Frans, Akash

**Recommendations** - We recommend that you follow the qml tutorial available on Qt website. This should give you an understanding of the flexibilities it offers. Looking at existing [standard widgets](https://github.com/jasp-stats/jasp-desktop/tree/development/JASP-Desktop/widgets) that JASP offers would help in getting to know the codebase. 



