The following steps need to be performed if you want to publish a new version to PyPI.

You need to have pythons build and twine package installed. (python3 -m pip install --upgrade build twine) The following steps need to be performed if you want to publish a new version to PyPI.

In the root-directory of the repository:

Open setup.py and change the version, e.g. version = 1.0.3

```
export NPVERSION=v1.0.3 # CHANGE THIS
python -m build
python -m twine upload dist/*
git tag -a $NPVERSION
git push origin $NPVERSION
rm -rf dist/* ; rm -rf news_please.egg-info/*
```

