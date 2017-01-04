# Automatic style checking

We are working on a pre-commit script that will make sure any staged files conform to the guidelines in the style guide.

Currently the script is located here: https://github.com/stenskjaer/pre-commit-script/blob/master/pre-commit

It will be added to the *helpers* directory when it is mature enough.

# Usage

The script should be added to the .git/hooks-directory of any project containing files conforming to the LBP schema. The title of the script must be `pre-commit`. This can be done either by symlinking the script or copying it into the directory.

When committing one or more staged files, it will run the test specified for the relevant file types. If the files do not comply, the commit will fail and the git log will give a report of problems.

# Tests
XML-files:
- indentation
- whitespace

# Dependencies
- Python 2.7.
- Emacs: Indentation and whitespace is checked with functions embedded in the Emacs editor. It must be available on the system (version 17 or later, which is a very old release, so if you have Emacs, you probably have a more recent version than that).