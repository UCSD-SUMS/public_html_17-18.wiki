This wiki contains some basic documentation on how to use or edit the website.

# Technical Information

The website is set up using the Hakyll static site generator, which is written in the Haskell programming language.  The `site.hs` file contains the code for our site.

Since we have a mirror of the site set up on github pages, the `master` branch is reserved for the build static version of the website.  All of the website sources are on the `hakyll` branch, and this is where all changes should be made.  Whenever changes are pushed to GitHub, our CircleCI builder builds the website and, if the build is successful, deploys it.

If you want to get a local copy of the website, here is the all-in-one list of commands to run; the only major dependency is the Haskell tool [https://www.haskellstack.org/](stack):

```bash
git clone https://github.com/UCSD-SUMS/UCSD-SUMS.github.io.git
cd UCSD-SUMS.github.io
git checkout hakyll
stack build
stack exec site watch
```
If you do not have the correct version of the Glasgow Haskell Compiler installed, the command `stack setup` will install it into a project-specific directory.

If you make changes or add any event files, the site will be automatically rebuilt and your local webserver will serve an updated version of it.  However, if you change the website logic in `site.hs`, you must stop the site watch and re-run the `stack build` and `stack exec site watch` commands.