#1) Getting started with development

If you are here, you are either a developer or modder looking to create or modify content or code. Good. This page is intended to get you started with as few issues as possible. If you need any help, please drop by our **[chat room](http://chat.stackexchange.com/rooms/16134/tcg-creation)** and we will help the best we can. If you don't have access to talk there, **just [post an issue](https://github.com/Cardshifter/Cardshifter/issues/new) saying you need chat access**, along with your user name, and we will grant you access. 

That said...

---

##Synchronize

First, you need to [download and install Git](https://git-scm.com/downloads), our version control system. This works on all operating systems, and is usually operated from the console/terminal on your computer. Once that is done, you need a directory/folder on your PC to keep Cardshifter content. Create a directory of your choice, like `C:\Cardshifter` (Windows) or `/Users/yourname/Cardshifter` (Mac OS X). 

Once you have that set up, open your terminal, set it to your current directory using `cd C:\Cardshifter` (or whatever it is). Then, type `git checkout develop` which will download the files from the repository to your local directory.

_For a list of other useful Git commands, [see this list that we put together](https://github.com/Cardshifter/extra-resources/blob/master/git-build-etc./git-instructions.txt)_

Some file editing can also be done using the web interface on [Github](https://github.com/Cardshifter/Cardshifter), although it is significantly more limited, and does not allow you to build and run the gme. You can create a [Pull Request](https://github.com/Cardshifter/Cardshifter/compare/develop...master) or [Fork](https://github.com/Cardshifter/Cardshifter/compare#fork-destination-box) the repository as well, if you would rather. 

---

##Get local

To be able to modify the files, you will need some kind of Java editor. We **strongly recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)** as that is what most of the team uses. However, it is possible to get it working with [Eclipse](https://eclipse.org/downloads/) as well. It has _not_ been tested with Netbeans. 

The following tutorials will be focused on IntelliJ IDEA, including screenshots.

---

_Note: The colors might look different depending on the color setting you use, but all the things should be in the same place._

After you install and start IDEA, you will want to _Import Project_

![Import](http://i.imgur.com/dxHvWWn.png)

... then browse to the _Cardshifter_ directory you checked out using Git. 

![Browse to Cardshifter](http://i.imgur.com/8xMUGlZ.png)

Then, you need to select _Gradle_ as your external model:

![Select Gradle](http://i.imgur.com/ZXjsl4a.png)

Then you should see a screen like this, albeit the paths will be different according to what directory the project is in on your computer. Just make sure the end of your path is `build.gradle`. Then just click **Finish** at the bottom. 

![build.gradle](http://i.imgur.com/VYv5pIc.png)

It will take a bit to build the project, a minute or two at most. Once it is done building, you should see a screen with the project folders on the left. You might see a notice like this one. If so, click **Add root**.

![add root](http://i.imgur.com/6QSAVr1.png)

Then, you will want to Right-click (or Ctrl+Click on OS X) the very top `Cardshifter` directory, then select _Open module settings_ (towards the bottom):

![module settings](http://i.imgur.com/UYDu9nT.png)

Then go to _Project Settings -> Project_ and choose _Project language level_ **8** (Lambdas, type annotations, etc):

![Java 8](http://i.imgur.com/srHtFWE.png)

##What now?

Keep going to [Running the application](https://github.com/Cardshifter/Cardshifter/wiki/2- Running-the-application)