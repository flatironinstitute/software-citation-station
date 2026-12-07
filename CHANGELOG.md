Changelog
---------

# v1.5
- Feat: New button for toggling whether to auto-add dependencies
- Feat: New button for uploading a .txt or .yml/.yaml and parse to auto-add packages from a pip freeze or conda env export call
- Feat: Categories and languages are now defined as lists/arrays so that each software can have multiple, this is also possible on the submission form
- Feat: Add feature_tags as an option in the JSON, which allows you to just cite specific suboptions within the package
- Feat: Features can now depend on other software in the station, as well as or instead of having their own BibTeX. These dependencies are added like any other when auto-add dependencies is on
- Feat: Zenodo version lists are now cached and refreshed daily, so the version picker loads them from the cache and only asks Zenodo directly for packages that aren't cached yet. When Zenodo has more than one record for the same version, the cache uses the newest one
- Feat: First pass at accessibility: alt text for images and better colour contrast on links
- Change: The site has moved to https://flatironinstitute.github.io/software-citation-station/ (repository: flatironinstitute/software-citation-station) and now carries Flatiron Institute and Simons Foundation branding and acknowledgement
- Bug fix: Zenodo changed its API (it now rejects unencoded queries and page sizes above 25), which broke version lookups. Requests now follow the new rules and errors are handled

# v1.4
- Bug fix: Zenodo reduced their page limit to 100, so we implemented pagination internally to avoid crashing when asking for Zenodo versions

# v1.3
- Bug fix: Copy information for new software now tracks edits to the initial values

# v1.2
- Better version checking for SCS
- Added ability to link directly to certain packages on the page and auto click them.

# v1.1
First GitHub release
