# Manifest file
It's like a package.json

# Content.js
This is the script that's running in the foreground.
[The difference between Content and Background files](https://medium.com/@vanessajimenez_85032/chrome-extensions-content-scripts-vs-background-scripts-7bbd01f9dbe6)

# Bg.js - [more info here](https://developer.chrome.com/extensions/background_pages)
_any cross-site requests should be made from the background.js page._
This the background script that runs outside the context of a page but within the context of a browser. They are activated once when you install the plugin and — as long as the plugin remains installed — remain active as long as they have at least one (1) listener registered.

How to use the extension right now:
- Go to the extensions page in your Chrome/Brave browser.
- Toggle Developer mode
- Load package (The markjoy repo)

RESOURCES:
- [How to use FETCH api and CRUD operations within our popup.js file](https://medium.com/@9cv9official/what-are-get-post-put-patch-delete-a-walkthrough-with-javascripts-fetch-api-17be31755d28)