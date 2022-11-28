If you're a web developer, you can use _whatever_ software you're comfortable with to develop a web application like this demo.

If you're new to developing applications running in the browser, here are some suggestions to make things easier:
## Developer Software
1. [VS Code](https://code.visualstudio.com/)
1. [Chrome browser](https://www.google.com/chrome/) or [Firefox Browser](https://www.mozilla.org/)
1. Any VNC software.

## Developer machine OS
MacOS, Windows, Linux are all adequate, we used MacOS.

## Why:
1. VS Code: Because you need to test whether your code to manipulate hardware peripherals (such as serial ports) works well, the easiest way is to run the code directly on the Chipsee industrial PC. But uploading the code to the Chipsee PC every time you make a change to the code is not convenient. We found VS Code's [remote development](https://code.visualstudio.com/docs/remote/remote-overview) feature very handy, it allows you to make a change on your developer's PC, save the file, and the code is directly modified on your Chipsee PC, as if you're writing code directly on the Chipsee PC, which removes all the extra step such as uploading and downloading the code to Chipsee PC. If you don't like VSCode, you can also use VIM, by SSH into your Chipsee PC from your developer's PC, you're also editing the code directly on the Chipsee PC. Using VS Code is not mandatory for developing application on Chipsee PC, if you prefer Jetbrains products, or if you have a Sublime Text at your hand, they're all perfectly fine.
1. Browser: Since our demo is a web application running in the browser, we can expose the app server's port to local network, and check if everything looks good on developer's PC. Chrome and Firefox have good debug tools for debugging a web application. With the browsers' developer tool, you can press F12, set the window dimension to be the same as your Chipsee PC's resolution, and see if things are correctly placed on your screen. If things look good, you can move your hand to your Chipsee PC, open the browser and see if the webpages are as good. Most of the time they should look identical, occasionally, some fonts might look differently, but it's OK, by specifying a font, they should look identical again. Only when you need to press or touch the Chipsee PC screen should you test only on the Chipsee PC, sometimes the browser's response of touching a screen is different from clicking with a mouse. But most of the time, you should be safe developing on the developer PC's browser.
1. VNC: VNC is not necessary, it gets handy when you need a mouse and a keyboard on your Chipsee PC. If you happen to not have an extra keyboard for your Chipsee PC, a VNC allows you to use the developer PC to operate the Chipsee PC, such as clicking to open the browser or input some characters, like visiting localhost:5000 on your browser.

All the above 3 software are free for commercial use, or have free alternatives, you don't need to pay for them, they can be downloaded on their official websites.