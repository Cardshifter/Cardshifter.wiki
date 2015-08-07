#2) Running the application

Assuming you want through [Step 1: Getting started with development](https://github.com/Cardshifter/Cardshifter/wiki/1--Getting-started-with-development), here is where we pick up.

---

##Running the client

You can double-press <kbd>shift</kbd> to open the code base search. You will first want to search for `GameClient.java`, then go to the _Run_ menu, which should start this application. You might get a menu like this:

![](http://i.imgur.com/aPRAtTS.png)

If so, try to reproduce the settings in the above screenshot.

**Note:** You need to set the Working directory to point to `Cardshifter/extra-resources` to be able to use the predefined decks. See "Setting up the working directory" below.

Barring that, you should get something like this:

![Game Client](http://i.imgur.com/C8c3bZJ.png)

If that works, great! If not, please consult the [chat room](http://chat.stackexchange.com/rooms/16134/tcg-creation). You can start a local game using the setting at the bottom (make sure you select an AI). 

---

##Running the server

Again double-tap <kbd>shift</kbd> but look for `ServerMain.java`. Again, go to _Run -> Run_ from there. Watch the console in IDEA. You should get a console message like:

    No security manager has been installed, you need to install one to be protected against malicious mods, 
    please refer to the documentation to install a correct security manager.
    CONTINUE AT YOUR OWN RISK
    Do you want to continue without a security manager? (y/n)

This is also normal, and will be addressed in later releases. There is nothing about the Cardshifter server that will compromise security. At your option, type <kbd>y</kbd> then <kbd>enter</kbd>. If you instead type <kbd>n</kbd>, the server will shut down and nothing else will happen.

Granted you've selected <kbd>y</kbd> at the last selection, your local server will start. Then, you can run `GameClient.java` as explained above. This should allow you to connect to your local server `127.0.0.1:4242` and join the lobby, and invite one of the AIs to a game. 

**Note:** You need to set the Working directory to point to `Cardshifter/extra-resources` to be able to start games. See "Setting up the working directory" below.

---

##Setting up the working directory

You need to set up the working directory for the client and server. This can be done through the Run/Debug Configurations menu in IDEA. Go to _Run -> Edit configurations..._ to edit this setting. Set the working directory to `Cardshifter/extra-resources` for both client and server.

![Server configuration](http://i.imgur.com/AuXQwvv.png)

This enables the predefined mods (from `extra-resources/mods`) to be found by the server. Without any mods no game can be started. For the client, this enables the predefined decks to be shown in the deck builder (from `extra-resources/decks`).

---

##Gradle

If you wish to build the game, you will need to do so using Gradle, which should already be set up correctly in IDEA. You can run Gradle commands from the console/terminal from the same directory as you use for Git. Here are the [most important commands to know](https://github.com/Cardshifter/extra-resources/blob/master/git-build-etc./gradle-instructions.txt).