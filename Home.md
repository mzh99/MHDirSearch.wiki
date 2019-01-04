**DirSearch** is a C# Class Library for directory searching and filtering.

Notes:  
* Filtering is supported by using traditional wildcard-matching, but also by file attributes. 
* File security is enforced as expected through .net and Windows security.
* Delegates (callbacks) can be used by the caller for every file, folder, and/or file-traversal exceptions. This can be used for progress indicators, logging, etc.

Currently targets .Net Standard 2.0 and .Net Framework 4.6.1.
To use the NuGet package, refer to: [OCSS.Util.DirSearch](https://www.nuget.org/packages/OCSS.Util.DirSearch/)