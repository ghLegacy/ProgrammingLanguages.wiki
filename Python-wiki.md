# Python
Style guide for python coding: https://www.python.org/dev/peps/pep-0008/#imports
## Pylint
Official documentation: https://pylint.readthedocs.io/en/latest/intro.html
### How do I create a pylintrc file
rc file can be created in any of the following locations based on requirement:

* /etc/pylintrc for default global configuration
* ~/.pylintrc for default user configuration
* <your project>/pylintrc for default project configuration (used when you'll run pylint <your project>)

$ pylint --generate-rcfile > ~/.pylintrc
