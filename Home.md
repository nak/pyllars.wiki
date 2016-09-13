Welcome to the pyllars wiki!

Contacts:
John Rusnak:  Technical Lead

Requirements
============

Must use castxml with support for TypeAlias which is currently on a branch of the CastXML github project. This is required if any part of your project or its dependencies uses type alias c++ feature.

Running
=======
For now, to try this out, change diectory to pyllars/pyllars/test and run

% PYTHONPATH=.. python setup.py build_ext

The script assumes castxml in /usr/local/bin/castxml