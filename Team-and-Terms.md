# The Team

The team behind InteractML for Unreal:

* Creative Director: 🔗[Phoenix Perry](https://twitter.com/phoenixperry)
* Senior Software Developer: 🔗[Sam Swain](https://twitter.com/ga5p0d3)
* Machine Learning Lead: 🔗[Rebecca Fiebrink](https://twitter.com/RebeccaFiebrink)
* Artist in residence: 🔗[Bruno Martelli](https://twitter.com/gibsonmartelli)
* RapidLib Machine Learning Library Developer: 🔗[Michael Zbyszynski](https://www.gold.ac.uk/computing/people/zbyszynski-michael/)

# The Software

## InteractML

InteractML for Unreal is built as a C++ code plugin with some third party software built and linked in.

* InteractML itself is licensed under the 🔗[MIT License](https://github.com/Interactml/iml-ue4/blob/master/LICENSE).
* Source code is available in the 🔗[InteractML GitHub repo](https://github.com/Interactml/iml-ue4).

It is effectively a wrapper for RapidLib machine learning library, but also indirectly referencing other software it uses internally.

## RapidLib

* BSD 3-Clause license
* [RapidLib on Github](https://github.com/mzed/RapidLib)
* See [Source/3rdParty/LICENSE_RapidLib.txt](https://github.com/Interactml/iml-ue4/blob/master/Plugins/InteractML/Source/3rdParty/LICENSE_RapidLib.txt) for full details
* RapidLib provides the machine learning algorithm functionality core to the operation of the plugin. The plugin is an integration of RapidLib into Unreal, augmenting it with additional usability features.

Rapidlib References the following, but only the JSON functionality is actually (indirectly) used by InteractML.

* JSON
* BayesFilter - Not needed for InteractML functionality
* LIBSVM - Not needed for InteractML functionality

## JSON

* [JSON on Github](https://github.com/open-source-parsers/jsoncpp) (used to be at http://jsoncpp.sourceforge.net/)
* Public Domain (deferring to [MIT License](http://en.wikipedia.org/wiki/MIT_License) where PB not recognised)
* See [Source/3rdParty/LICENSE_JSON.txt](https://github.com/Interactml/iml-ue4/blob/master/Plugins/InteractML/Source/3rdParty/LICENSE_JSON.txt) for full details
* Dependency of RapidLib

## BayesFilter

* [BayesFilter On Github](https://github.com/ircam-ismm/bayesfilter)
	* bayesfilter has been authored by Jules Françoise : jules.francoise@ircam.fr
	* Copyright (C) 2013-2014 by IRCAM - Centre Pompidou. All Rights Reserved.
* See [Source/3rdParty/LICENSE_BayesFilter.txt](https://github.com/Interactml/iml-ue4/blob/master/Plugins/InteractML/Source/3rdParty/LICENSE_BayesFilter.txt) for full details
* Dependency of RapidLib (functionality not used by InteractML plugin)

## LIBSVM

* [LibSVM Home site](https://www.csie.ntu.edu.tw/~cjlin/libsvm/)
* [LibSVM on Github](https://github.com/cjlin1/libsvm)
	* Chih-Chung Chang and Chih-Jen Lin, LIBSVM : a library for support vector machines.
	* ACM Transactions on Intelligent Systems and Technology, 2:27:1--27:27, 2011.
	* Software available at http://www.csie.ntu.edu.tw/~cjlin/libsvm
* See [Source/3rdParty/LICENSE_LibSVM.txt](https://github.com/Interactml/iml-ue4/blob/master/Plugins/InteractML/Source/3rdParty/LICENSE_LibSVM.txt) for full details
* Dependency of RapidLib (functionality not used by InteractML plugin)


----
👈 [[Introduction]] | 🏠 [[Home]] | [[Setup]] 👉 