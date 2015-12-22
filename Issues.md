Opening a wiki page since issues are not enabled..

* My earlier observation was right, I think. If we have a project with multiple libraries, with _Y_ depending on _X_, if I make a change to _X_, and then call `new-build` in _Y_, it will not notice it needs to relink it with _X_. 

* Is there any way to emulate (manually) the behaviour of `cabal repl` and `cabal exec ghci`?