Cardshifter development uses the Git version control system. This allows for development to happen independently by multiple contributors together, and for all that work to be merged together for releases. This page will give an overview of the primary branches for each repository. 

If you want to work on an issue, branch off from the main development branch of the repository and commit your changes. When done, open a pull request on Github to get your contribution reviewed before being merged with the rest of the code.

_**Note**: There are usually a few other branches than those mentioned here, created for working on something more specific. These are often temporary. For questions, see the commit history or ask involved contributors for details.._

####[Main repository](https://github.com/Cardshifter/Cardshifter/tree/mods)

This is where the core development of the game components happens. The repository is primarily Java and Groovy languages. 

- [`master`](https://github.com/Cardshifter/Cardshifter/tree/master): The _"official release"_ branch. This is updated only upon new releases.

- [`develop`](https://github.com/Cardshifter/Cardshifter/tree/develop): The _"pre-release"_ branch which merges development from all branches except `master` and is updated more often, after new development additions are tested. When _"snapshot"_ versions are created, they usually come from this branch.

####[HTML-Client](https://github.com/Cardshifter/HTML-Client)

- [`master`](https://github.com/Cardshifter/HTML-Client/tree/master): If you play Cardshifter using the web client, it is running code from this branch. Code is added to `master` after it is tested and functional. 

- [`develop`](https://github.com/Cardshifter/HTML-Client/tree/develop): Code added to the web client which is not ready for release yet. 

####[Cardshifter.com website](https://github.com/Cardshifter/cardshifter.github.io)

- [`master`](https://github.com/Cardshifter/cardshifter.github.io/tree/master): This branch contains the official Cardshifter.com website. Updates are pushed to this branch when content is added.
