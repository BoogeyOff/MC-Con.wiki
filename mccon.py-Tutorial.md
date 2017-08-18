# Add some life to your Python console output
Ok, so of course we all love Python (this is done in **v2.7**). I've developed this module to give python console applications a bit more "zing". Often there's a lot of text output, but not necessarily all of it is equally important to the user. You might want to highlight some things in colour.

So that's how this got started and in the end evolved into something a bit more meaty, with a few more features, both for new and old pythonistas:
* Multi-colour text output, with more ways to customise the formatting than you can poke a stick at
* Automatic echoing of all stdout and stderr output to a log file
* Stderr output is automatically printed in red and easily visually recognisable
* The code tries to group multiple stderr prints into batches, to avoid intermixing of stdout and stderr print messages
* Time-stamping of print messages, if you so choose to do so. Great as a server event log
* Ability to switch into _user_ mode, which skips the printing of background events to the console
* A couple of convenience functions grouped into the same module, such as `user_input()`, which combines `raw_input()` and `getpass()` into one; and `print_exception()` which hooks into traceback. Just one import for your application code, instead of three, I guess... works for me!

So, with **NO COLOUR** the console is a rather boring (almost sane) place that looks like this:
...
With MCCON, we can make things a little bit more interesting, if not crazy:
...

## So let's Learn how to use mccon.py

### 1. First, Initialise the Module