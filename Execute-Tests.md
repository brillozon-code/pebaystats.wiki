
To execute the tests and check for passing:

    make test

or:

    python setup.py test

Running the tests using ```setup.py``` will install the test dependencies, which includes
the ```scipy``` package.  That may take awhile.

Once the test version of ```scipy``` has been installed, you can execute the tests and observe
the output as it runs:

    PYTHONPATH=$(pwd)/.eggs/scipy-0.18.1-py2.7-linux-x86_64.egg nosetests -s
