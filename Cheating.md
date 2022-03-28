## Cheats Menu

The cheats menu is a feature that the developer intentionally added in (see) [Discussion post #8](https://github.com/pikapower9080/banana-simulator/discussions/8). They can be accessed by clicking the heading in the settings menu 6 times. This will change the heading text to "Cheats Menu :o" and a few buttons will appear. These buttons make it easier to test things, and also to mess around.

## Javascript

Since this game is programmed in javascript, you can use the console in your browser to modify save values. You'll need to know a bit about javascript for this one. To open the console you will need to use keyboard shortcuts or menus since right clicking is disabled. Depending on your browser, you might be able to open the inspect element menu and console by pressing f12 or command/control shift i. If you use chrome, you can show inspect element/devtools under more tools in the menu.

Make sure that you select the console tab. You will see messages that the game has printed out for debugging reasons and errors.
![Screen Shot 2022-03-28 at 5 32 46 PM](https://user-images.githubusercontent.com/48164825/160490941-e1c84fab-93a1-4870-87a4-2e3a13d631a9.png)

You may notice that you can type. The most basic thing you can do is type `points = 9999999` you can replace 99999999 with whatever number you want, even negative ones. There are many other things you can do, but I won't explain them. If you know javascript, you can [read the game's main code](https://pikapower9080.github.io/banana-simulator/main.js) and see some of the stuff you can change (the variables).

## Save editing

In the devtools, find the application tab (you may have to expand the menu). For the easiest experience, add /wipe to the end of your url or click the link in settings. Don't worry, this **will not wipe your save** unless of course you type in the randomly generated words. In the application tab, select the dropdown next to pikapower9080.github.io and click on LocalStorage. From there you can directly edit anything saved. Once you're ready, go back to the main game by deleting the /wipe from your url.

## Javascript bookmarks

One easy way to cheat is to create a new bookmark and set its url to `javascript:var amount=prompt("How many bananas would you like?");points=parseInt(amount);` and then clicking it while in game. If you can't use the bookmark or don't want to, simply paste the code into your url bar and make sure that you add javascript: to the front again, as some browsers will remove it when it's pasted as a safety measure. Now enter the amount of bananas you want into the prompt and there you have it!