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

## So let's Learn how to use mccon.py

### 1. Import and Initialise the Module
I tend to do the 'double' import like this for flexibility
<pre><code>
# mccontest.py

from mccon import *
import mccon

from sys import argv # to automatically name the log file

# all parameters are optional
init(
    colour              = True,
    log                 = argv[0].replace('.py','-log') + '.txt', \
    default_prefix      = argv[0].replace('.py',''), \
    log_stderr          = True, \
    print_stderr_header = True \
)
</pre></code>

The above code sets us up with a colour output capabilities and starts logging all console output to a file called mccon-log.txt. 

A few accompanying remarks: 
* By default `log` is `None`, which results in no logging
* Logging <u>appends</u> to the file's contents. Previous logging to the same file remains intact
* Setting `log_stderr` to `False` will not log std_err output to file
* `print_std_err_header` is for printing a block intro line above an std_err console output block

### 2. Basic Usage
The text formatting functions of this module are mostly implemented through context managers. So it the following example:

<pre><code>
print 'Boring message - nothing to see here'

with user():
    print "This message is intended to get the user's attention"

with warn():
    print 'User warn() for warning messages!'

with error():
    print 'And when things get really bad, use error()'
</code></pre>
The result is as follows:

![](https://user-images.githubusercontent.com/30621049/29484712-c0dd72f6-8507-11e7-8845-0f171397b5e4.png)

### 3. Let's add some logging into the mix
Sometimes you want your console output to be time-stamped. This is easily achieved. See if you can figure out if there's going to be any difference in the resulting formatting in the examples below
<pre><code>
# use the log() context manager for time-stamped messages

with log(), user():
    print "This message is time-stamped by using log()" 

with user(), log():
    print "This is also time-stamped", "can you see the slight difference?"
</code></pre>

This will print out:

![]( https://user-images.githubusercontent.com/30621049/29484799-fffe4b52-8509-11e7-8e3b-537e47ffc8ac.png)

Simply, in one case, the `user()` highlighting starts before the log message is printed. Also, notice that our friend the  `SEPARATOR` has made an appearance. He will always be printed in a dull grey colour to not steal the show. His job is to make the importing of the resulting file log easier into a spreadsheet by using him as a delineator.

Ok, so let's also do some logging with a status field, using `logstat`. There's INFO, WARN and ERRO available for that:
<pre><code>
# no argument defaults to INFO
with logstat():
    print 'Time-stamped information message'

with logstat(WARN):
    print 'Time-stamped warning message'

with logstat(ERRO):
    print 'Time-stamped error message'
</code></pre>

![](https://user-images.githubusercontent.com/30621049/29484894-dff32c40-850b-11e7-92cb-7bee49da636f.png)

Oh wait, maybe we should have used `user()` in conjunction with the `WARN` and `ERRO` statuses (why not ERROR? - just wanted to make it fit into 4 characters).

### 4. Let's now get fully into it with some more Advanced Printing
I'll throw this code at you and we will dissect the results in a minute:
<pre><code>
mccon.highlights['Error'] = mccon.gen_color(33,True)        # colour code 33, bright. Yellow
mccon.highlights[mccon.prefix] = mccon.gen_color(39,True)   # colour code 39, bright. White

with user(), highlight(['1'],['message']), \                # default highlighting, and 'low-lighting'
    highmap({'2' : mccon.gen_color(36,True)}):              # highlight with a specific colour (cyan)
    with logstat():
        print "Error message 1"
    with logstat():
        print "Error message 2"
</code></pre>
Yep, it's a bit of a handful:

![](https://user-images.githubusercontent.com/30621049/29486563-71d8affc-852c-11e7-83e4-1ca0789c9187.png)

A whole bunch of stuff happening here:
* Firstly, we've permanently assigned highlighting for the words 'Error' and '.\mc-contest' via `mccon.highlights`, using the `gen_color` function. This highlighting applies to ALL print statements from now on - wherever the specified words are seen. For a complete description of colour codes, check out <https://en.wikipedia.org/wiki/ANSI_escape_code#Colors>. Note that a (rather obvious) limitation is that it won't highlight words across multiple print statements
* Then we've also applied some temporary word highlighting with the `highlight` and `highmap` contexts. The former applies default highlight and 'low-lighting' to the words supplied. The latter applies the specific colour to each word.
* Finally, notice that `logstat()` is applied twice separately. If we didn't do that, then the timestamp wouldn't be part of the second printed message. This is a limitation of the `log()` and `logstat()` context managers. Just apply them separately to each print statement and you'll be fine

### 5. User Mode
So you know how we've been using the `user()` context quite extensively. The other way this comes in handy is when select User Mode. User mode ensures that only print statements surrounded by the `user()` and `user_err()` (for stderr output) contexts get printed.  This is particularly handy if you have a background server thread running that's constantly printing events (or worse - exceptions), but when the user interacts via the command prompt, you really don't want those background events to be printed at all!
This is achieved by selecting user mode:
<pre><code>
mccon.user_mode=True  #False by default. 

#then reset later when no longer required
</code></pre>

### 6. Standard Error Stream Output
By default, all stderr output will be printed in red, prepended with + on a dark-red background, like this:

![](https://user-images.githubusercontent.com/30621049/29486663-e3938a8e-852e-11e7-88e7-cc168290f1db.png)

But you can also customise the header block at the top (or not have it at all - see `init()`), like it's been done above, as follows:
<pre><code>
        try:
            x = z/0
        except:
            with pre(threading.current_thread().name+'-'+str(z)):
                print_exception("There's an issue in the err thread")
</code></pre>

* We've used the `pre()` context to tell us which tread is actually producing the error. This works with standard print statements too. 
* The `print_exception()` function is provided in mccon for convenience only - it's just a call to traceback

### 7. Capturing User Input - One Function to Rule them all
As a bit of a convenience I've combined `raw_input()` and `pass.getpass()` into one combined colourful prompt function. When in user mode, it gives you nice colourful command input. When not in user mode, any input text appears in dark grey.
If you select `visible=False`, the input isn't echoed, and only ******** is echoed to file. In the example below: we capture user mode input, invisible user mode input and non-user mode input
<pre><code>
mccon.user_mode=True
passw = user_input(msg='User> ')
passw = user_input(msg='Password> ',visible=False)
mccon.user_mode=False
value = user_input()
</code></pre>
Which givesus this:

![](https://user-images.githubusercontent.com/30621049/29486760-24c8f0aa-8531-11e7-91a2-1be380ed6e59.png)

### 8. Thread-safe printing

The mccon code tries to keep different prints from different threads separate and not garble messages, with a focus between stderr and stdout not overlapping. But if you find you're STILL experiencing overlap between print messages from different threads (which is an issue even without mccon) - then mccon comes to the rescue with explicitly thread-safe printing. For this, use the `lock` variable:
<pre><code>
#one thread:
with mccon.lock, user():
    print "Phew, I'm","glad","this","won't","get","broken","apart"

#other thread:
with mccon.lock, pre(threading.current_thread().name+'-'+str(z)):
                print_exception("There's an issue in the err thread")

</code></pre>

And generating this at a rather high rate we get:

![](https://user-images.githubusercontent.com/30621049/29486830-907022a0-8532-11e7-9b9e-b98b29e13e61.png)


### 9. Customising Further
Just in case you wanna customise things a bit further, you can! Here's a random selection on different stuff to modify:
<pre><code>
# change the field separator
mccon.SEPARATOR = ' '

#change the timestamped message prefix
mccon.prefix = 'myprefix'

# add an extra status field
mccon.stat_highlight['STAT'] = get_colour(32,True)

# change the prompt colour to bright blue
mccon.PROMPT_COLOUR = gen_colour(34,1)

# change the stderr "batching" delay timer:
mccon.timeout = 0.05   # default 0.02

# change the datetime format to 4 digit year and only 0.1 second-accuracy
mccon.datetime_format = ("%Y-%m-%d %H:%M:%S.%f",-5)

# default is ("%y-%m-%d %H:%M:%S.%f",-3)
</code></pre>

And one final hint - if you want to gt really fancy, I'm pretty sure the syntax highlighting will also work with regular expressions. Can anyone come up with a syntax highlight scheme for python source?
