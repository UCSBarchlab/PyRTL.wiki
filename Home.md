
Notes on pushing the next version to PyPI

1. increment version counts in setup and docs
2. python3.5 setup.py bdist_wheel
3. git commit -a -m 'next version'
4. git tag 0.8.3
5. git push --tags origin development
6. python setup.py sdist upload -r pypitest
7. check that it worked here: https://testpypi.python.org/pypi
8. python setup.py sdist upload -r pypi