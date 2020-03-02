# Updating Syd Upstream
- Setup this repo as a blank local D8 site
- Ensure local dev files [aren't tracked](https://github.com/TincanPipPip/Syd-Upstream/wiki/D8-Local-development) 
- Thoroughly test all changes locally
- When satisfied, export config/compile theme
- Update `CHANGELOG.md` outlining all changes
- Push changes to master
- Checkout `spektrix` branch and `git merge master`, then `git push`

## Updating Syd Spektrix Upstream
- To make changes to the Spektrix upstream only, `git checkout spektrix`
- Add a remote to the Spektrix Upstream repo `git remote add spektrix git@github.com:TincanPipPip/Syd-Upstream-Spektrix.git`
- When pushing ensure you push to main repo, and then `git push spektrix master` to push changes to the Spektrix upstream