You can install topydo as any other Python package, by executing the following steps:

`python setup.py build`
`python setup.py install`

This will install in the global Python site directory. If you don't have write permissions, you can install it in a custom prefix:

`python setup.py install --prefix=$HOME/usr`

Make sure to add $PREFIX/lib/python2.7/site_packages to the `PYTHONPATH` environment variable.
Also add $PREFIX/bin to your $PATH, such that the `topydo` command works.

Optionally, you can alias `topydo` to something shorter in your .bashrc or .zshrc file:

    alias t="topydo"
    alias tx="t ls -x"

Configuration
-------------

You can configure topydo by adding a .topydo file in your home directory. An
example configuration file can be found in the bin directory.

The [[configuration]] page explains all the configuration items.

Once installed, you can run `topydo`.