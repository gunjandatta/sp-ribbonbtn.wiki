# Code Solution

Now that we have created and configured the project, it's time for the fun stuff.

## Source Code

- src/cfg.ts - The configuration file for the project assets.
- src/index.ts - The main source file for the project.
- src/myInfo.ts - The "My Information" class.

### myInfo.ts

The [gd-sprest](https://gunjandatta.github.io) library has Helper components to make SharePoint development easier.

#### Import the Components

```
import { Helper, Web } from "gd-sprest";
```

#### Create the Class

We will use the class constructor to create the ribbon link. We'll want to wait for the page to be loaded, to ensure the top ribbon bar element exists.

```
/**
 * My Info
 */
export class MyInfo {
    // Constructor
    constructor() {
        // Wait for the page to be loaded
        window.addEventListener("load", () => {
            // Create the ribbon button
            Helper.RibbonLink({
                id: "myInfo",
                title: "My Info",
                onClick: this.showUserInfo
            })
        });
    }
}
```

#### Show User Information Method

The show information method will load the current user's information from the REST API. Afterwards, it will display the user's information in a modal dialog.

```
// Method to show the user information
private showUserInfo() {
    // Display a loading dialog
    Helper.SP.ModalDialog.showWaitScreenWithNoClose("Loading Your Info...");

    // Get the current user's information
    Web().CurrentUser().execute(userInfo => {
        // Create the element to contain the user information
        let elUserInfo = document.createElement("div");
        elUserInfo.innerHTML = [
            '<h1>' + userInfo.Title + '</h1>',
            '<h3>Email Address: ' + userInfo.Email + '</h3>',
            '<h3>Site Admin: ' + (userInfo.IsSiteAdmin ? "Yes" : "No") + '</h3>'
        ].join('\n');

        // Close the loading dialog
        Helper.SP.ModalDialog.commonModalDialogClose();

        // Display the user's information in a modal dialog
        Helper.SP.ModalDialog.showModalDialog({
            title: "My Information",
            html: elUserInfo
        });
    });
}
```