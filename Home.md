
Push Notes:

increment version counts in setup and docs
python3.5 setup.py bdist_wheel
git commit -a -m 'next version'
git tag 0.8.3
git push --tags origin development
python setup.py sdist upload -r pypitest
check that it worked here: https://testpypi.python.org/pypi
python setup.py sdist upload -r pypi