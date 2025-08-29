<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Change version in mathics/version.py](#change-version-in-mathicsversionpy)
- [Make release branch:](#make-release-branch)
- [Update Changes](#update-changes)
- [Check package from github](#check-package-from-github)
- [Make packages and check](#make-packages-and-check)
- [Release on Github](#release-on-github)
- [Upload the release to PyPI](#upload-the-release-to-pypi)
- [Post-Release](#post-release)

<!-- markdown-toc end -->
# Get latest sources:

    $ git pull

# Change version in mathics/version.py

Update `__version__` in `mathicsscript/version.py`.


    $ source mathicsscript/version.py # to set in POSIX shell
    $ echo $__version__


# Make release branch:

    $ git checkout -b release-$__version__
    $ git commit -m"Get ready for release $__version__" .


# Update Changes

    $ make ChangeLog
    $ codespell ChangeLog

If ChangeLog has spelling typos, make the corrections and:

    $ cp ChangeLog ChangeLog-spell-corrected
    $ mv ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog-spell-corrected

If the diff looks like it captures the corrections:

    $ diff -u ChangeLog ChangeLog-spell-corrected > ChangeLog-spell-corrected.diff


Update `NEWS.md` from `ChangeLog`.


    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Check package from github

Todo: turn this into a script in `admin-tools`

    $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local 3.10.9
    $ pip install -e git+https://github.com/mathics3/mathicsscript.git#egg=mathicsscript
    $ mathicsscript --version
    $ mathicsscript -c "1+2"
    $ pip install -e git+https://github.com/mathics3/mathicsscript.git#egg=mathicsscript[full]
    # Try out: Plot[Sin[x], {x, 0, 2 Pi}]
    # Try out: Graphics3D[Sphere[]]
    $ pip uninstall mathicsscript
    $ popd

# Make packages and check

    $ ./admin-tools/check-versions.sh
    $ ./admin-tools/make-dist.sh
    $ twine check dist/mathicsscript-$__version__*

# Release on Github

Goto https://github.com/mathics3/mathicsscript/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ git pull # to pull down new tag
    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/mathics3/mathicsscript.git@${__version__}#egg=mathicsscript
    $ mathicsscript --version
    $ mathicsscript -c '1+2'
    $ pip uninstall mathicsscript
    $ popd

# Upload the release to PyPI

Upload it to PyPI with twine
```bash
$ twine upload dist/mathicsscript-${__version__}*
```

Move uploaded versions to `dist/uploaded`.

# Post-Release

* Update `__version__` to `NEXT_VERSION.dev0`
* Update docker setup
* Announce release on Google-Groups pages
  * https://groups.google.com/forum/#!forum/mathics-devel,
  * https://groups.google.com/forum/#!forum/mathics-users, and
  * https://groups.google.com/g/sage-develsage-users
