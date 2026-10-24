## void-packages: Package Update (general)

### One-time setup
- [ ] Fork and clone void-packages
- [ ] Add the `upstream` remote
- [ ] `./xbps-src binary-bootstrap`
- [ ] Install `xtools` (`xbump`, `xgensum`, `xlint`, `xi`, `xlocate`)
- [ ] Set `git config user.name` and `user.email` (email matches GitHub)
- [ ] SSH key added to GitHub
- [ ] Read `CONTRIBUTING.md` and Void's global contributing policy

### Find update candidates
- [ ] `./xbps-src update-check <pkg>`
- [ ] Check open and closed PRs (`is:pr <pkg>`)
- [ ] Upstream: official release tag, changelog, breaking changes
- [ ] Check file changes between tags (`git diff --name-status -M <old> <new>`)
- [ ] Read the template: `maintainer`, `distfiles`, `do_install`, patches, `post_patch`

### Branch
- [ ] `git fetch upstream`
- [ ] New branch from `upstream/master`, never from your fork's `master`
- [ ] One branch per package

### Edit the template
- [ ] Set `version=`
- [ ] Reset `revision=` (to 1 or remove it)
- [ ] Regenerate `checksum=` (`xbump` or `xgensum -i <pkg>`)
- [ ] Adjust the template if needed (files, dependencies, patches)
- [ ] Leave `maintainer=` unchanged
- [ ] On soname change: `common/shlibs` and revbumps of dependent packages

### Build and test
- [ ] `./xbps-src -Q pkg <pkg>` (native, with tests)
- [ ] Optional: cross-build (`./xbps-src -a <arch> pkg <pkg>`)
- [ ] `xlint srcpkgs/<pkg>/template`
- [ ] Check package contents (`xbps-query --repository=<repo> -f <pkg>`)
- [ ] Install the package (`xi -R <repo> <pkg>`)
- [ ] Runtime test: actually run the software

### Commit
- [ ] One commit per package
- [ ] Message: `<pkg>: update to <version>.`
- [ ] Check author and email (`git log -1 --format='%an <%ae>'`)
- [ ] `git status` clean

### Pull request
- [ ] Push the branch
- [ ] Open PR against `void-linux/void-packages` `master`
- [ ] Fill in the form: tested, architecture and libc, mark cross-builds
- [ ] Wait for CI and check failures

### Review
- [ ] Apply changes with `git add`, `git commit --amend`, `git push -f`
- [ ] Do not close and reopen the PR
- [ ] For longer work: draft or `[WIP]` in the title

### Special cases
- [ ] Orphaned package (`orphan@voidlinux.org`): mention adoption in the commit (`update to X, adopt.`)
- [ ] Package that may collide with files from other packages: compare file lists, use `xlocate`
- [ ] Very long builds: `[ci skip]` and test several architectures locally