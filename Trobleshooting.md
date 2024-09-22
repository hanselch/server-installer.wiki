For any problems that are not found in here, please go to the [issues tab](https://github.com/hanselch/server-installer/issues) on top to submit a ticket and I will help as soon as I can!

---

## `gdown` not recognizing link to google drive zip folder!

This is based on a bug with version control ([#1](https://github.com/hanselch/server-installer/issues/1)).

### Double check if you have the correct `gdown` version.

To do this, open you command prompt app (Win+S then 'command prompt') and enter the command below:

`py -m pip show gdown`

The correct version should show as `Version: 5.2.0` or anything over version 5!

### Upgrade `gdown`

If it is not shown the correct version, do the following:
1. Keeping/opening up command prompt, enter the following command: `py -m pip install gdown --upgrade`
2. Double check again if you have the correct version, which again, should be `Version: 5.2.0`!

Alternatively, you can get the specific version by entering: `py -m pip install gdown==5.2.0` if you don't have it installed at all!

