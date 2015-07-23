**Note:** This document is taken from development practices for Synoptic (another cool project developed at UW) and modified according to Quick Fix Scout project's needs. For the original document see: http://code.google.com/p/synoptic/wiki/DocsDevelopment

# Introduction #

---

Quick Fix Scout is and Eclipse plug-in written in Java and is developed using [Eclipse](http://www.eclipse.org/).

For a description of Quick Fix Scout, see http://www.kivancmuslu.com/Quick_Fix_Scout/Home.html.

For a detail description of our development practices, see [DevelopmentPractices](DevelopmentPractices.md).

# Working with the repository #

---

**TODO: Fill details**

# Code Documentation #

---

We prefer to maintain code documentation as close to the code as possible. This means that you should strive to maintain _code documentation_ in the code, not on the wiki.

# Useful Eclipse Plugins and Other Tools #

---

We have found the following plugins to be useful during development, so we recommend that you install and use them.

  * [MercurialEclipse](http://www.javaforge.com/project/HGE) : integrates Hg with Eclipse
  * [EclEmma](http://www.eclemma.org/) : provides code coverage feedback
  * [FindBugs](http://findbugs.sourceforge.net/) : finds common bugs
  * [JDepend](http://andrei.gmxhome.de/jdepend4eclipse/) : tracks class dependencies in a project
  * [CheckStyle](http://eclipse-cs.sourceforge.net/) : checks code style and alerts you of problems
  * [Emacs+](http://www.mulgasoft.com/emacsplus/installation-details) : in-depth integration of emacs with Eclipse

We also use [Crystal](http://code.google.com/p/crystalvc/), a tool for proactive detection of conflict in Hg. Follow the user manual to set up Crystal.