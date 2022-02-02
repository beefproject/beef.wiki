### Summary

Describe the following things:

     * Objective:   This module checks if the LastPass extension is installed and active
     * Date:        2013.Uupdated 2022
     * Author/s:    xntrik, DeezyE
     * Browsers:    Firefox
     * Code         [Code](https://github.com/beefproject/beef/tree/master/modules/browser/detect_lastpass)

### Internal Working

The module looks for the presence of LastPass extension artifacts within a page.
Either via the background image added to input fields:

![Input field](https://user-images.githubusercontent.com/36595182/152074398-1ced8414-7bcd-4f93-a5ad-ae0847661a96.png)

Or via the LastPass iframe 

![image](https://user-images.githubusercontent.com/36595182/152074444-5985e832-4e45-4450-b2b4-ca3339238837.png)

The module will output result to the UI depending on which artifact was found

### Screenshots
If there are any Screenshots that are used in describing the module in the above two images, or any other images that might help to understand the module, put them here.

### Feedback

Applicable feedback for the module goes here. 