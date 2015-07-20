### Dependencies

Make sure `glib`, `json-glib`, `libpurple` (`pidgin`), and `zlib` are installed with their headers and development information.

If these packages came from the distribution's repository, they will likely need additional development packages, usually suffixed with `-dev`.

#### Debian and Derivatives (Ubuntu, Mint, etc)
  - Only required for git builds (not release tarballs):
    - `autoconf`
    - `automake`
    - `libtool`
    - `mercurial`
  - `build-essential`
  - `libglib2.0-dev`
  - `libjson-glib-dev`
  - `libpurple-dev`
  - `zlib1g-dev`

### Compiling

You can build either from a release tarball (which is slightly easier and takes less time), or from the latest git/mercurial revision (if you *really* need something not included in the last release).

#### From A Release Tarball

Download the latest [release tarball](https://github.com/jgeboski/purple-facebook/releases).

    $ tar xvf purple-facebook-*.tar.gz
    $ cd purple-facebook-*
    $ ./configure
    $ make

#### From the Git Repository

Building from this git repository additionally requires autoconf, automake and mercurial (for `update.sh`).

    $ git clone https://github.com/jgeboski/purple-facebook.git
    $ cd purple-facebook
    $ ./autogen.sh
    $ make

### Installing

#### As a package

If your operating system uses a package manager to keep track of files and programs, it's best to follow this approach. Install checkinstall, i.e. by running `sudo apt-get install checkinstall` in Ubuntu. Following command will make a package and install it:

    $ sudo checkinstall

#### System-Wide Installation

For most cases just running this as root (with su or sudo) will be enough:

    # make install

This will install it to `/usr/lib/purple-2`

#### Local Installation (to your user home)

    $ mkdir -p ~/.purple/plugins
    $ cp pidgin/libpurple/protocols/facebook/.libs/libfacebook.so ~/.purple/plugins

### Using the Plugin

See: [Basic Usage](Home#basic-usage)