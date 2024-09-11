Sometimes while using the rConfig UI the browser may respond with a 'Server Error' message. This can lack context and not be specific as to the nature of the problem. If you carry out some advanced troubleshooting, you may find the rConfig server responds to the browser with a 500 or 422 status code, again without a specific error message. This is by design. Take the steps below to get the specific error, and rConfig support will be better able to assist. 


Enable debugging in the .env file
```bash
cd /var/www/html/rconfig6/current
vi .env
change 
APP_DEBUG=false
to 
APP_DEBUG=true
save the file, then run the clear command
php artisan rconfig:clear-all
 
```
Once all of this is completed, hard refresh your browser by typing ctrl+shift+r. Or restart it and login to rConfig again.  The final step is to navigate to the location where you discovered the UI issue or error. Before repeating that error or issue. Open your browsers dev tools. 

 

Google Chrome/ MS Edge:
Console Logs in Chrome:

In Google Chrome, the Console Logs are available as a part of [Chrome Dev Tools](https://developer.chrome.com/docs/devtools/).

To open the dedicated Console panel, either:

Press Ctrl+Shift+J (Windows / Linux) or Cmd+Opt+J (Mac).
Mozilla FireFox:
Console logs in FireFox

In Mozilla FireFox, the Console Logs are available as a part of FireFox [developer tools](https://firefox-source-docs.mozilla.org/devtools-user/index.html).

To [open the Web Console](https://firefox-source-docs.mozilla.org/devtools-user/web_console/ui_tour/index.html):

Either select "Web Console" from the Web Developer submenu in the Firefox Menu (or Tools menu if you display the menu bar or are on Mac OS X)
or press the Ctrl+Shift+K (Command+Option+K on OS X) keyboard shortcut.
 

In the Console Tab, you can find the current error messages (Displayed in Red) along with other console level information such as warnings and info. 



![image](https://github.com/user-attachments/assets/a1b51fe8-36aa-44ef-b61a-5c67031d5ad1)


Network Logs in Chrome:

In general, Network panel is used when you need to make sure that resources are being downloaded or uploaded as expected. Open DevTools by pressing Control+Shift+I or Command+Option+I (Mac). Refresh the contents of the webpage.

❗️Alert: It is important to open the Network Tab before performing any action that results in an issue. This is done to properly preserve the network traffic data, one among which could be the error. Alternatively, Reload the page to start getting the logs.

Finding the Error: Scroll through the network logs to find entries with "Red" font, such as the one below:
![image](https://github.com/user-attachments/assets/0fff5b54-b069-4279-b1ea-eef560cb3e5b)

 
Once you have capture the errors, and details within each of the errors please submit a ticket to support with your findings, and this will help us to quickly identify the issue for you.

At this point you may want to reverse the changes to the .env file.