(...and other platforms)

Debugging logs can often be very useful for determining the root cause
of an issue. Please note, these logs often contain **sensitive** data,
and are likely not ideal for posting in the issue tracker, or anywhere
public for that matter. If a log has has been request from you, it is
preferred you email it directly to the developer, jgeboski@gmail.com, to prevent
from publicly displaying the log. By emailing a debugging log to the
developer, you understand there is a risk of your sensitive information
potentially being exposed. Before submitting a debugging log, it is
recommended you change you password, or reset your app password.

### Rebuilding

Before debugging can begin, the plugin must be compiled with debugging
support. Once debugging support has been enabled, one of the two
supported environment variables can be defined to enable debugging
output. This can be used in unison with debuggers such as GDB, which
should enable easier tracing of bugs.

Enable debugging support:

    $ ./autogen.sh --enable-debug

(and continue the build and installation as usual, "make", "make install", etc)

### Generate a debug log

    $ PURPLE_UNSAFE_DEBUG=1 PURPLE_VERBOSE_DEBUG=1 pidgin --debug &> pidgin.log

### Obtaining a GDB backtrace

    $ PURPLE_UNSAFE_DEBUG=1 PURPLE_VERBOSE_DEBUG=1 gdb \
        -ex 'handle SIGPIPE nostop noprint pass' \
        -ex "set breakpoint pending on" \
        -ex "set pagination off" \
        -ex run -ex bt \
        --args pidgin --debug