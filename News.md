# New Repositories!

New repositories are available on packagecloud. The others will be discontinued. Just check the main [README](https://github.com/alanfranz/docker-rpm-builder/blob/v1/README.md)

# Releases

## 1.14
 * Fix: a small glitch with base64 decoding inside the container
 * Fix: don't spawn an interactive shell if something bad happens when fetching dependencies

## 1.8

* Fix some small glitches with ownership inside the container
* let the user choose the output ownership
* Add test to verify our scripts are executable
* Cleanup install instructions
* Remove dependency on assumeyes for yum.conf

## 1.7 

First public working release.