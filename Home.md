This wiki is for development of the [Cabal](http://www.haskell.org/cabal) project.

Cabal is a Common Architecture for Building Applications and Libraries in the [Haskell](http://www.haskell.org) programming language. It was originally the subject of a [proposal](http://www.haskell.org/cabal/proposal/) by a team of influential Haskell implementors to unify the then-disparate methods for turning a collection of `.hs` files into a program that could be run. It consists of several components:

* The Cabal package specification format, for writing files that contain metadata about a Haskell library or program, such as its name, version, author, build dependencies, etc.
* The Cabal library, which parses files in the format of the same name and translates them into compilerspeak.
* The [[cabal-install]] tool, which provides a nice interface for fetching packages from the package repository Hackage, and using Cabal to configure, compile, and install them.

## Resources for users

The [Cabal website](http://www.haskell.org/cabal/) has a bunch of documentation and related resources, including the [user guide](http://www.haskell.org/cabal/users-guide/), and is probably where anyone interested in *using* Cabal should go for help.

Some things have been written sufficiently recently that they haven't made it into the guide yet:

* [[Upgrading tests]]

### Reporting bugs

We use the GitHub [issue tracker](https://github.com/haskell/cabal/issues?state=open) for both Cabal and cabal-install.

## Resources for developers

General information:

* [[Style guide]] – there isn't one yet, but there's a discussion about what there should be.
* Have a look at the content [[migrated from the Hackage Trac wiki|Migration from trac]].
* [[Making a release]] - step-by-step guide to making a release of Cabal and cabal-install.

For asking questions:

* The development [mailing list](http://www.haskell.org/mailman/listinfo/cabal-devel).
* The `#hackage` IRC channel on Freenode.

## This wiki

Information that should be attached to development of the Cabal library and cabal-install tool goes on this wiki. Information about how to use Cabal or cabal-install should end up in the user's guide, but drafting something to go in there counts as development information, so goes on the wiki :)

If you want a quick chat, go to IRC. If you want a thoughtful discussion, go to the mailing list. If that discussion proves fruitful, write a wiki article about it! Much wisdom is stored in ML archives but inscrutable to the casual observer; wiki articles are much easier to find and update.

GitHub wikis are built on [Gollum](https://github.com/gollum/gollum), and information on how to use them is detailed [in its README](https://github.com/gollum/gollum/blob/master/README.md). They support a variety of markup languages, but for consistency's sake, we should probably stick to using Markdown everywhere.