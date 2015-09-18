Frequently Asked Questions

* [How do I reset the *trainer administrator password* if I forget it?](https://github.com/OpenInternet/co-pilot/wiki/FAQ#how-do-i-reset-the-trainer-administrator-password-if-i-forget-it)



### How do I reset the *trainer administrator password* if I forget it?

The easiest way to reset your trainer administrator password if you forget it is to delete the co-pilot database. If you are using the [default CoPilot configuration](https://github.com/OpenInternet/co-pilot/blob/master/templates/base_config.py#L8) this is located at "/var/lib/copilot/copilot_app.db" This will belete the trainer defaults (AP name, AP password, Trainer Admin password, auto-selection of currently enabled profile) but should not delete any existing profiles. 