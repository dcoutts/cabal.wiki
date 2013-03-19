Cabal used to be hosted in a darcs repository with an accompanying Trac for bugs and a wiki. However, the popularity of github was too much to resist, and the project was moved to git some time in April 2012 (cf.  [16ed5a5a](https://github.com/haskell/cabal/commit/16ed5a5a7dd6079f1aadb7db5d486604003e3697)).

The issues were imported en masse. Unfortunately, the issue numbers didn't quite match up, so cross-references were broken. However, they're normally fewer than 10 apart, and each original Trac ID is included in the imported tickets, so it's generally possible to find what you were looking for by manually tweaking the ticket number.

The [wiki](http://hackage.haskell.org/trac/hackage/wiki/WikiStart) was not mass-imported, but we have begun importing it page-by-page, updating syntax where necessary. While I'm looking at pages this closely, I've divided them into the following (purely provisional) categories:

### Things that have been read over and seem relevant and up-to-date (March 2013)

* [cabal upload](cabal-upload)
* [Upgrading tests](Upgrading-tests)

### Things that are outdated but could use revival:

* [cabal-install](cabal-install)
* [Custom build interface](Custom-build-interface)
* [Source Guide](Source-Guide)

### Things that may or may not be worth reviving:

* [Cabal 2](Cabal-2)
* [Constraint Solving](Constraint-Solving)

### Things probably of purely archival interest:

* [Cabal configurations](Cabal-configurations)

### Things not yet imported:

* [DependencyAnalysis](http://hackage.haskell.org/trac/hackage/wiki/DependencyAnalysis)
* [DependencyResolution](http://hackage.haskell.org/trac/hackage/wiki/DependencyResolution)
* [ExtendingCabal](http://hackage.haskell.org/trac/hackage/wiki/ExtendingCabal)
* [HBuild](http://hackage.haskell.org/trac/hackage/wiki/HBuild)
* [PackageDescriptionSemantics](http://hackage.haskell.org/trac/hackage/wiki/PackageDescriptionSemantics)
* [PackageEnvironments](http://hackage.haskell.org/trac/hackage/wiki/PackageEnvironments)
* [RubyGems](http://hackage.haskell.org/trac/hackage/wiki/RubyGems)
* [SCons](http://hackage.haskell.org/trac/hackage/wiki/SCons)
* [SandboxedBuildsAndIsolatedEnvironments](http://hackage.haskell.org/trac/hackage/wiki/SandboxedBuildsAndIsolatedEnvironments)
* [StableInterfaces](http://hackage.haskell.org/trac/hackage/wiki/StableInterfaces)
* [WikiStart](http://hackage.haskell.org/trac/hackage/wiki/WikiStart)

### Things not part of the import:

* HackageDB/\*
* Trac stuff:
 * InterMapTxt
 * InterTrac
 * InterWiki
 * PageTemplates
 * RecentChanges
 * SandBox
 * TitleIndex
 * Trac\*
 * Wiki\* (apart from WikiStart)
* TicketDifficulties is no longer relevant.
