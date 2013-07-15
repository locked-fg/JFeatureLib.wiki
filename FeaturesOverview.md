#summary Features and Detectors implemented or planned so far
#labels Featured

= Image Features =
  * AutoColorCorrelogram (since v1.2.0) Based on _[http://doi.ieeecomputersociety.org/10.1109/CVPR.1997.609412 Image Indexing Using Color Correlograms]_.
  * CEDD
  * Color Histogram
  * FCTH
  * Fuzzy Histogram 
  * FuzzyOpponentHistogram
  * Gabor
  * Haralick Texture Features ([http://en.wikipedia.org/wiki/Co-occurrence_matrix Wikipedia], [http://scholar.google.de/scholar?q=Textural+features+for+image+classification Google Scholar])
  * Histograms:
    * Gray-Histogram
    * RGB Histogram, including possibility to only extract Red, Green or Blue histograms
    * HSB Histogram, including possibility to only extract Hue, Saturation or Brightness histograms
  * JCD 
  * LumnanceLayout           
  * MPEG7ColorLayout
  * MPEG7EdgeHistogram
  * Statistical Moments. The first 4 statistical moments: Mean, Standard Deviation, Skewneess and Kurtosis
  * OpponentHistorgam
  * PHoG (Pyramid Histograms of Oriented Gradients) Based on _[http://www.robots.ox.ac.uk/~vgg/publications/2007/Bosch07/ Representing Shape with a Spatial Pyramid Kernel]_.
  * ReferenceColorSimilarity 
  * [http://labun.com/imagej-surf/ SURF]
  * Sift Wrapper for the SIFT binary. The binary can be obtained [http://www.cs.ubc.ca/~lowe/keypoints/ here]
  * Tamura
  * Thumbnail

Some Features support masking. Masking can be used to extract features only from a certain part of the input image.
A list of the feature descriptor capabilities can be obtained by 
{{{
java -cp JFeatureLib-x.x.x-jar-with-dependencies.jar de.lmu.ifi.dbs.jfeaturelib.utils.Extractor --list-capabilities

AutoColorCorrelogram     : [DOES_8G, DOES_8C, DOES_16, DOES_32, DOES_RGB]
CEDD                     : [NoChanges, DOES_8G, DOES_8C, DOES_32, DOES_RGB]
ColorHistogram           : [Masking, NoChanges, DOES_8C, DOES_16, DOES_32, DOES_RGB]
FCTH                     : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
FuzzyHistogram           : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
FuzzyOpponentHistogram   : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Gabor                    : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Haralick                 : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Histogram                : [Masking, NoChanges, DOES_8G, DOES_8C, DOES_RGB]
JCD                      : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
LumnanceLayout           : [DOES_8G]
MPEG7ColorLayout         : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
MPEG7EdgeHistogram       : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Moments                  : [DOES_8G, DOES_8C, DOES_16, DOES_32, DOES_RGB]
OpponentHistogram        : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
PHOG                     : [Masking, DOES_8G, DOES_8C, DOES_16, DOES_32]
ReferenceColorSimilarity : [Masking, NoChanges, DOES_8C, DOES_16, DOES_32, DOES_RGB]
SURF                     : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Sift                     : [DOES_8G]
Tamura                   : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
Thumbnail                : [NoChanges, DOES_8G, DOES_8C, DOES_RGB]
}}}

Several implementations of features are origininally located in the [http://lire.googlecode.com Lire]-Project. JFeatureLib provides wrapper methods/classes so that these features can be extracted like others, too.

----

= Point Detectors =
 * [http://svg.dmi.unict.it/iplab/imagej/Plugins/Feature%20Point%20Detectors/Harris/harris.htm Harris Corner Detector]
 * [http://code.google.com/p/jfeaturelib/wiki/Moravec Moravec]
 * [http://code.google.com/p/jfeaturelib/wiki/TrajkovicHedley Trajkovic And Hedley]
 * [http://code.google.com/p/jfeaturelib/wiki/FAST FAST] - ([http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.60.3991&rep=rep1&type=pdf paper]) 
----

= Edge Detectors =
  * [http://en.wikipedia.org/wiki/Edge_detection Sobel-Operator] (in edgeDetector.Kernel)
  * [http://en.wikipedia.org/wiki/Edge_detection Scharr-Operator] (in edgeDetector.Kernel)
  * [http://en.wikipedia.org/wiki/Edge_detection Prewitt-Operator] (in edgeDetector.Kernel)
  * [http://en.wikipedia.org/wiki/Kirsch-Operator Kirsch-Operator]
  * [http://www.graphics.pku.edu.cn/members/chenyisong/lectures/readings/Canny86pami.pdf Canny ]
  * [http://de.wikipedia.org/wiki/Marr-Hildreth-Operator Marr-Hildreth] ([http://cirl.lcsr.jhu.edu/wiki/images/7/77/MarrHildreth.pdf paper])
  * [http://users.fmrib.ox.ac.uk/~steve/susan/susan/node2.html SUSAN]
  * [http://en.wikipedia.org/wiki/Roberts_Cross Roberts-Operator]
  * [http://en.wikipedia.org/wiki/Discrete_Laplace_operator Laplace-Filter] ([http://svg.dmi.unict.it/iplab/imagej/Plugins/Forensics/Filters/PAGINE%20HTML/Laplaciano.html ImageJ Plugin])
  * Derivative of Gaussian ([http://svg.dmi.unict.it/iplab/imagej/Plugins/Edge%20Detectors/Canny/EdgeDetection.htm DroG])
----

= Shape Features =
(keep in mind that those only work on binarized images, see issue 15)
  * AdaptiveGridResolution
  * CentroidBoundaryDistance
  * CentroidFeature
  * Compactness
  * Eccentricity
  * Extremal Points
  * PolygonEvolution
  * Profiles
  * SquareModelShapeMatrix (since v1.1.0) also known as GridDescriptor. Based on _[http://scholar.google.de/scholar?q="Invariant+shape+description+and+measure+of+object+similarity" Invariant shape description and measure of object similarity]_
----

= Sources for other Features/Detectors =
Several other features and point detectors are described and evaluated in the following publications:
  * [http://www.dtic.mil/cgi-bin/GetTRDoc?AD=ADA457992&Location=U2&doc=GetTRDoc.pdf Hough transformation]
  * [http://www.springerlink.com/index/16K40W2J465L3521.pdf HIP Histogram Intensity Patches]
  * [http://www.ee.columbia.edu/~sfchang/course/vis/REF/sikora01.pdf MPEG7]
  * [http://www.springerlink.com/content/k062m660066wl2j6/ Evaluation of Interest Point Detectors and Feature Descriptors for Visual Tracking]
  * [http://www.springerlink.com/content/k4v378g251624x64/ Evaluation of Interest Point Detectors ]

  * http://users.ecs.soton.ac.uk/msn/book/new_demo/ 
  * [http://www.springerlink.com/content/ngx06074r126x362/ CenSurE]
  * [http://dl.acm.org/citation.cfm?id=134841 Histogram Intersection, Histogram Backprojection]
  * [http://opencv.willowgarage.com/wiki/ OpenCV]
  * http://koen.me/research/colordescriptors/readme
  * http://www.semanticmetadata.net/features/
    * ColorLayout (measures color distribution in an image)
    * ScalableColor (basically a color histogram)
    * EdgeHistogram (measures edginess)
    * DominantColor (measure dominant colors)
  * http://svg.dmi.unict.it/iplab/imagej/index.htm GPL licenced for jFeatureLib
  * Surface Roughness (issue 1)  [http://www.gcsca.net/IJ/SurfCharJ.html ImageJ Plugin and description]
  * [http://www.sciencedirect.com/science/article/pii/S107731421100186X Low-dimensional and comprehensive color texture description]
  * [http://de.wikipedia.org/wiki/Interest-Operator#Moravec-Operator Interest Operators]

Shape descriptors
  * [http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.89.431&rep=rep1&type=pdf Zernike moments]
  * [http://hal.archives-ouvertes.fr/docs/00/44/60/37/PDF/ARS-Journal-SurveyPatternRecognition.pdf Shape Survey]
  * [http://cdn.intechopen.com/pdfs/5781/InTech-A_survey_of_shape_feature_extraction_techniques.pdf another Shape Survey]

Edge Detectors:
  * http://en.wikipedia.org/wiki/Edge_detection / http://de.wikipedia.org/wiki/Kantendetektion include the links to
  * Kontrastverstärker