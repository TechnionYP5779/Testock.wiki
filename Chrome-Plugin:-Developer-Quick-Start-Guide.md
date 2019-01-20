## Testock Chrome Plugin?
In order to make the upload process faster for the end user, our client asked us to look into the possibility of adding a chrome plugin the will help users upload their scans directly from the website where they are downloading them

### Where is the code for the plugin?
The code of the chrome plugin is included in this repository under `src/app/chrome-plugin`

### How do I activate it in my browser?
Follow these easy steps:
1. Open your chrome browser
2. Enter `chrome://extensions` in the url bar
3. Enable `developer mode` in the top right corner
4. Click on the `upload unpacked` button the in options bar (left-hand side of the screen)
5. In the dialog, navigate to `<testock-repository>/src/app/chrome-plugin` and click OK
6. You are good to go!

### How does the plugin work?
1. Navigate to `https://grades.technion.ac.il/`
2. Enter a course page and download an exam solution
3. A popup will appear, offering you to contribute you exam solution. Click the green button.
4. You will be redirected to Testock. Just drag and drop the downloaded pdf file and you are good to go!

### How to continue developing the plugin
1. Make changes to the javascript files, just as you would edit any other code in the project (throught WebStorm). Don't forget to save the changes
2. Enter `chrome://extensions` in the url bar
3. In the `Testock Plugin` card, click the refresh button. The changes you made to the code will now be loaded.
4. Examine your changes
5. Don't forget to follow the GitFlow methodology when committing and pushing changes to the server.