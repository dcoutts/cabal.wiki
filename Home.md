This wiki is for the [Cabal](http://www.haskell.org/cabal) project.

Cabal is a **C**ommon **A**rchitecture for **B**uilding **A**pplications and **L**ibraries in the [Haskell](http://www.haskell.org) programming language. It was originally the product of a [proposal](http://www.haskell.org/cabal/proposal/) by a team of influential Haskell implemetors to unify the then-disparate methods for turning a collection of `.hs` files into a program that could be run. It consists of several components:

* The Cabal package specification format, for writing files that contain metadata about a Haskell library or program, such as its name, version, author, build dependencies, etc.
* The Cabal library, which parses files in the format of the same name and translates them into compilerspeak.
* The [[cabal-install]] tool, which provides a nice interface for fetching packages from the package repository Hackage, and using Cabal to configure, compile, and install them.

There is a [mailing list](http://www.haskell.org/mailman/listinfo/cabal-devel) for people interested in the development of Cabal.