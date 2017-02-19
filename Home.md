Welcome to the UCSD-SUMS.github.io wiki!

# Updating the Website

All changes and updates should be made on the `hakyll` branch.

```bash
git clone https://github.com/UCSD-SUMS/UCSD-SUMS.github.io.git
cd UCSD-SUMS.github.io
git checkout hakyll
stack build
stack exec site watch
```