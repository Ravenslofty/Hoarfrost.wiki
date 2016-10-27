# An unnamed chess protocol
v0.0.0 - [semantic versioning](http://semver.org/).

By Matthew Brades.

Created on 27th October, 2016.

Last edited on 27th October, 2016.

## Why do we need another chess protocol?

I will admit that further dividing the chess engine community at first seems like a very bad idea. We already need Polyglot and WB2UCI for getting a chess program to talk to a GUI like Fritz or Winboard. But it is my opinion that these protocols have flaws in them that cannot be fixed without incompatibly changing the specification. Thus, I have decided that it would be best to start from a clean slate.

# The problems with CECP (XBoard protocol)
- It's old.
 - XBoard was originally written as a GUI for GNUChess 4, which predates the 21st century. This results in the protocol having idioms like

    ```
    easy
    hard
    ``` 