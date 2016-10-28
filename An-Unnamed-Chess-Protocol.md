# An unnamed chess protocol
v0.0.0 - [semantic versioning](http://semver.org/).

By Matthew Brades.

Created on 27th October, 2016.

Last edited on 27th October, 2016.

## Why do we need another chess protocol?

I will admit that further dividing the chess engine community at first seems like a very bad idea. We already need Polyglot and WB2UCI for getting a chess program to talk to a GUI like Fritz or Winboard. But it is my opinion that these protocols have flaws in them that cannot be fixed without incompatibly changing the specification. Thus, I have decided that it would be best to start from a clean slate.

# The problems with CECP (XBoard protocol)
- It's old.
 - XBoard was originally written as a GUI for GNUChess 4, which predates the 21st century. This results in the protocol having [idioms](https://www.gnu.org/software/xboard/engine-intf.html#13) and backward compatibility cruft.
 - XBoard predates the concept of blitz testing, where engines play games with seconds for the whole game. This results in awkward workarounds like having `st` be given a float input when the specification calls for integers only.
- It's too liberal.
 - As a good example, `post` output is freeform text, which has to be parsed by GUIs so that they can show the full PV. Equally, you would be protocol compliant if you printed nothing.

# The problems with UCI
- It's hard to parse.
 - `position startpos moves e2e4 c7c5 g1f3 d7d6 d2d4 c5d4 f3d4 g8f6 b1c3 a7a6 c1g5 e7e6 f2f4 d8b6 d1d2 b6b2` Equally, `go` is full of so many subcommands it causes serious headaches to parse.
- It's stateless.
 - UCI sends the entire move path, so engines have to start at the beginning and make all of the moves in the list to get the board state.

# Lessons learned
- From UCI:
 - Use millisecond clocks to allow for fast time controls.
 - Avoid repeating yourself in the name of statelessness.
 - The core command stream should remain constant and unchanged.
- From XBoard:
 - One command should do one thing.
 - The protocol should be extensible.