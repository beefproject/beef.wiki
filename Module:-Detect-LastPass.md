### Summary

Describe the following things:

* Objective:   This module checks if the LastPass extension is installed and active
* Date:        2013.Updated 2022
* Authors:     xntrik, DeezyE
* Browsers:    Firefox, Chrome
* Code:        [modules/browser/detect_lastpass](https://github.com/beefproject/beef/tree/master/modules/browser/detect_lastpass)

### Internal Working
The module first generates a hidden `<input>` field within the page `<body>`. 
The hidden `<input>` field is intended to allow the LastPass extension to add it's unique attribute artifacts within the page even if there would normally be no forms present. 
The detection of the LastPass artifacts occurs either via the background image added to input fields:

[[Images/lastpass_input_field.png|align=center]]

Or via the LastPass iframe 

[[Images/lastpass_password_save_iframe.png|align=center]]

The module will output result to the UI depending on which artifact was found

[[Images/lastpass_beefUI_output.png|align=center]]

#### Firefox Specific Considerations

Firefox requires some user interaction on a page (clicks) in order to allow the browser extension to read updated HTML on the page. 
So for successful detection of the generated (hidden) input field, there is an additional 5 second timeout which is intended to allow the user to interact with the page thus allowing the LastPass extension to add it's attributes to the `<input>` field.
