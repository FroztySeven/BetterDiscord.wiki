# Install BetterDiscord v2 dev

#### REQUIREMENTS

* Github desktop client https://desktop.github.com/
* Node.js java script runtime https://nodejs.org/en/

> BetterDiscord v2 Github repository https://github.com/JsSucks/BetterDiscordApp

#### INSTALLATION PROCESS
1. First make sure you have the Github desktop client installed on your computer. Open the software and log in with your Github account to reach it's dashboard.

2. Now you need to clone a repository, do the following

   ![](https://i.imgur.com/IBPqPK2.png)

3. Click on the URL tab and write the repository url in the text field, and set a local path on your hard drive for the repository to be downloaded to. After that, click the Clone button and a cloning process should start

   ![](https://i.imgur.com/iKqWCeL.png)

4. After the process is complete, the repository should now automatically be selected (on your left side)

   ![](https://i.imgur.com/h2qeNA3.png)

5. Make sure you are set to the required or recommended branch before doing anything else. In this case for installing BDv2, you want to stay on the master branch. (Switching branches will automatically download and replace everything inside your local repository location on your hard drive)

   ![](https://i.imgur.com/nt1yoBc.png)

6. Now you need to do some comamnd promot work, this step might require you to have node.js installed on your computer or else you probably can't continue. You will need to open the repository's path. To do this, right click the repository in your Github client and open it's path in the Command Prompt

   ![](https://i.imgur.com/RIvEq02.png)

   If you get this message saying Github is unable to find the Github Command Prompt. Ignore it and click "Open without Git".  
Installing it is not required, and the same thing can be done with the Command Prompt in Windows instead.

   ![](https://i.imgur.com/lFaM1gx.png)

7. Now you will compile the repository inside a Command Prompt by typing the command `npm install`. Press enter and wait for a good while, until the process is complete

   ![](https://i.imgur.com/CQkjUYr.png)

8. Continue with command 

   `xcopy /y /s "other\node-sass bindings\*" "node_modules\node-sass\vendor"` and it should copy 3 files.

   ![](https://i.imgur.com/iqbm0Db.png)

9. The last step in compiling is to actually run it, using command `npm run build`

   ![](https://i.imgur.com/Rg1rbMd.png)

10. Once done, you can finally close both your Github client and the Command Prompt. You will now need to change a config file from the Discord client you want to have BetterDiscord v2 installed on it.

11. Open your file explorer and navigate to one of the following locations, select the one you want to set up BDv2 for.
* C:\Users\USERNAME\AppData\Roaming\discord\LATEST VERSION NUMBER\modules\discord_desktop_core
* C:\Users\USERNAME\AppData\Roaming\discordcanary\LATEST VERSION NUMBER\modules\discord_desktop_core
* C:\Users\USERNAME\AppData\Roaming\discordptb\LATEST VERSION NUMBER\modules\discord_desktop_core

  ![](https://i.imgur.com/Y2Gv3NP.png)

12. Open the index.js file and add 2 lines

    `const { BetterDiscord } = require('PATHTOBDFORK/core/dist/main.js');`

    `const _betterDiscord = new BetterDiscord();`

  ![](https://i.imgur.com/gjNAQcH.png)

13. Make sure to change PATHTOBDFORK with the local directory you cloned the Github directory files to. 

Important: this line requires you to use the symbol / instead of \. Make sure you manually change that not already done

14. You can now start up your Discord client and if you've done every step correctly, you should now be having the development build of BetterDiscord v2 on your chosen version of Discord

   ![](https://i.imgur.com/C9nJSTH.png)

#### HELP, MY BDV2 IS GONE!
If your Discord client recieves updates and breaks BDv2. Go back and re-do step 11 and 12

#### HOW TO KEEP BDV2 UP TO DATE?
This development build does not update automatically. To manually update to the newest build, go back to step 4 - 9!

## Credits

Thanks to [.intrnl](https://github.com/intrnl) for helping me through the installation process of this documentation!

## License

BetterDiscord is released under the [MIT License](https://github.com/Jiiks/BetterDiscordApp/blob/v2/LICENSE).
