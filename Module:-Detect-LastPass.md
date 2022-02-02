### Summary

Describe the following things:

* Objective:   This module checks if the LastPass extension is installed and active
* Date:        2013.Updated 2022
* Authors:     xntrik, DeezyE
* Browsers:    Firefox, Chrome
* Code:        [modules/browser/detect_lastpass](https://github.com/beefproject/beef/tree/master/modules/browser/detect_lastpass)

### Internal Working

The module looks for the presence of LastPass extension artifacts within a page.
Either via the background image added to input fields:

[[Images/lastpass_input_field.png|align=center]]

Or via the LastPass iframe 

[[Images/lastpass_password_save_iframe.png|align=center]]

The module will output result to the UI depending on which artifact was found

[[Images/lastpass_beefUI_output.png|align=center]]
