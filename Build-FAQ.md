### I get `bash: gradlew: command not found` or similar errors.
Prefix the command with `./` to tell the shell that you're running a command from the current working directory rather than from `PATH`.

### There are errors when I try to Run both the server and a Java client at the same time in IDEA.
This is caused by IDEA trying to rebuild the project each time you press Run. Disable this under `Run -> Edit configurations...` by removing "Make" from "Before launch". Do this for the class you run last or both. You can manually build the project through IDEA with `Build -> Make project`.

![Edit configurations screenshot](http://i.imgur.com/haPWGuB.png)

### There are warnings about deprecation or unchecked operations when I build the project, should I be worried?
No, you don't worry have to worry. As long as it works you're fine.

### I can't run the JAR files created after I did `gradlew dist`.
The manifest is sometimes not generated properly when not running from a clean state. `gradlew clean dist` should do it.

### I get a `ClassDefNotFound` error when running the test suite!
[We know](https://github.com/Cardshifter/Cardshifter/issues/350). Running it from a clean state works: `gradlew clean test`.

### The tests take so long to run! I'm only interested in one/a few tests while developing.
I agree! You can run the tests of a single module to cut down the running time: try `gradlew clean :cardshifter-core:test` or `gradlew clean :cardshifter-server:test`. Just make sure to run the whole test suite before pushing.

### Building the LibGDX client fails this error message: `Could not find com.cardshifter:cardshifter-api:0.6.1-SNAPSHOT` (or any other version).
You need to install the main project to your local Maven repository. `cd` to the project root directory and run `gradlew install`.