1. Create a fresh clone:

        git clone https://github.com/DataBiosphere/terra-notebook-utils.git
        cd terra-notebook-utils/

1. Directly edit the version and bump:

        nano terra_notebook_utils/version.py
        git add terra_notebook_utils/version.py
        git commit -m "Bump version for release."
        git push origin master

1.  Set a tag for the release and push:

        git tag -a '0.8.2' -m '0.8.2'
        git push origin 0.8.2

1. Set up a virtualenv and install TNU from source as well as the upload packages:

       virtualenv -p python3.7 venv
       . venv/bin/activate
       pip install pip setuptools --upgrade
       pip install wheel twine --upgrade
       pip install .

1. **PyPI** - **WARNING**: This step cannot be redone!  First make sure that the proper credentials are in `~/.pypirc`, then:

        python setup.py bdist_wheel sdist
        twine upload dist/*whl

1. On GitHub create a release pointing to this tag. Include release notes giving an overview of bug fixes and new features in this release. Use the number of commits to `master` since the last release to see the changes. Note contributors.
