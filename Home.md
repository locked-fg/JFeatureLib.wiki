![](https://secure.travis-ci.org/locked-fg/JFeatureLib.png?branch=master&foo=.png)

# JFeatureLib #

The aim of **JFeatureLib** is to become a free library providing  reference implementations for
[several kinds of image features](FeaturesOverview) and point/region detectors used mainly in the research field of ComputerVision. 
If you want to know some more about the background and target audience, please [read on here](Background). 


## Recent News ##
  * 2013/07/14: [published v1.4.1](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.4.1-bin.zip&can=2)
  * 2013/05/04: [published v1.3.2](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.3.2-bin.zip), fixed dependency to google guava
  * 2013/02/20: [published v1.3.1](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.3.1-bin.zip&can=2), mainly fixed the issues 20 and 29
  * 2013/02/16: [published v1.3.0](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.3.0-bin.zip&can=2), Thanks to Erich Schubert
  * 2013/01/19: [published v1.2.0](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.2.0-bin.zip&can=2)
  * 2012/12/13: [published v1.1.0](https://code.google.com/p/jfeaturelib/downloads/detail?name=JFeatureLib-1.1.0-bin.zip&can=2), including a new shape descriptor (SquareModelShapeMatrix). Thanks to Johannes Stadler and Johannes Niedermayer
  * 2012/12/05: added a demo repo for some examples [here](http://demo.jfeaturelib.googlecode.com/git/) or [here](https://code.google.com/p/jfeaturelib/source/browse/?repo=demo)
  * 2012/11/17: released v1.0.1 as a bug fix release for the Extractor utility. Thanks to New Jersey’s science and technology university
  * 2012/11/12: [We are on Maven](https://oss.sonatype.org/content/groups/public/de/lmu/ifi/dbs/jfeaturelib/JFeatureLib/)
  * 2012/11/10: v1.0.0, fixed wrong package path, extended CLI, ...
  * 2012/11/05: created github mirror
  * 2012/11/02: released v0.4.0
  * 2012/10/01: v0.3.0, extended PHoG
  * 2012/09/29: added shape descriptors provided by Johannes Stadler and Johannes Niedermayer from the LMU munich
  * 2012/08/30: Added a [HowTo](HowTo) page that also shows how to extract features without coding
  
**[more ...](README)**


##Start using JFeatureLib##
The main ressources to start working with JFeatureLib are:

  * [download](https://code.google.com/p/jfeaturelib/downloads/list) the latest complete package including runnable Jar, API Docs and Sources
  * [Maven artifacts and downloads](https://oss.sonatype.org/content/repositories/releases/de/lmu/ifi/dbs/jfeaturelib/JFeatureLib/)
  * [Javadoc API](http://api.jfeaturelib.googlecode.com/git/)
  * The [HowTo](HowTo) page for a quick start if you just want to extract features


## How to get support ##
  * [google group](http://groups.google.com/group/JFeatureLib) code where announcements are posted. This is also a good place if you are seeking help.
  * [my Google+ profile](https://plus.google.com/107945158062341260943) where you can also contact me


## Reporting Bugs & Requesting Features ##
  * If you are experience a reproducible bug or 
  * if you are desperately missing a feature or
  * if you know some code to integrate (must be GPL-compatible!)
Then, please [file an issue](https://github.com/locked-fg/JFeatureLib/issues) in the issue tracker or write a mail/message to the [google group](http://groups.google.com/group/JFeatureLib google group) to share your experience.


## What about openCV? ##
OpenCV is a great ressource for CV algorithms! Have a look at the [documentation](http://opencv.willowgarage.com/documentation/cpp/index.html), and you will find several valuable algorithms for image recognition etc.

Yet the support of reference implementations of feature descriptors is limited. JFeatureLib in contrary aims at providing reference implementations for feature descriptors and not algorithms that use these features.