_Last update: 2015-08-11_

There are currently several game clients which can interact with the Cardshifter game server and the available game mods. Below is information provided about each one.

---

####libGDX client:

This is being developed with the goal of being the primary game client for desktop, Android and iOS platforms. libGDX enables a rich suite of graphics, animations, sounds, as well as the powerful tools made available by Java 8. 

Its development tends to be rather complex, hence the progress in making libGDX into a fully-fledged, modern and attractive game client has been ongoing since late 2014. The source code is largely contained within the **[gdx](https://github.com/Cardshifter/Cardshifter/tree/master/gdx)** directory in the primary repository.

_It also technically supports a HTML5 browser-based client via [GWT](http://www.gwtproject.org/), albeit it has proven difficult to make a reliable client due to limitations of the medium. There is no guarantee that this will be supported in future version._

---

####Web Client

Development for a native browser-based client has begun in July 2015 when the team decided that it would be advantageous for the potential player as well as developer to have a fully fledged client requiring no installation or downloads whatsoever, where a new player can just pick a server, log in, and start playing.

The client uses a mixture of HTML5, CSS3, AngularJS and similar web-oriented technologies. The source code resides in the **[HTML-Client](https://github.com/Cardshifter/HTML-Client)** repository. There are plans to host it on a public web server once it is functional, the URL will be added here once that is done. 

---

####JavaFX client: 

This is the first client which was developed in relation with the Cardshifter game. Development began around August 2014, but very few changes have been added since early 2015. Java 8 is required for it to function.

While this client is stable and can reliably be used for game testing and troubleshooting, there are no plans to make it into a fully-fledged client supporting rich game graphics, animations or sound. 

The source code is in the **[cardshifter-fx](https://github.com/Cardshifter/Cardshifter/tree/master/cardshifter-fx)** directory of the main repository, and is included with all [releases](https://github.com/Cardshifter/Cardshifter/releases), along with the game server. The file's naming convention is **`cardshifter-fx-0.0.0.jar`**, where **`0.0.0`** represents the release version. 

---
