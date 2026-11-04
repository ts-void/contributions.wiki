# Contribution - Step by Step

## Preparation

1. Fork the Repo [void-packages](https://github.com/void-linux/void-packages)

2. Clone the Repo & Enter Directory
   - Use `--depth 1` to save time and disk space
   - Clone the master only
   - cd void-packages

3. Set Upstream and Checkout
   git remote add upstream https://github.com/void-linux/void-packages.git
   git fetch upstream master --depth 1
   git checkout -b <paket>-update

4. Binary Bootstrap (Build Environment einrichten)
   ./xbps-src binary-bootstrap

5. Check for Updates
   ./xbps-src update-check <pkgname>  

6. Modify Template
   - set version
   - reset revision to 1

7. Generate Checksum
   xgensum -f -i <pkgname>

8. Build and Test
   ./xbps-src pkg <pkgname>
   ./xbps-src -Q pkg <pkgname>
   ./xbps-src -a armv6l pkg <pkgname>

9. Install local pkg and Test on System
   - xi -S <pkgname>
   - xbps-query -p pkgver <pkgname>
   - Functional Tests

10. Lint
    xlint <pkgname>

11. Check Changes in PKG Repository
    Example:
    git clone https://github.com/zsh-users/zsh-completions.git /tmp/zsh-completions
    cd /tmp/zsh-completions
    git diff --stat 0.35.0 0.36.0 -- src/
    git log --oneline 0.35.0..0.36.0

12. Commit
    - xbump <pkgname>

13. Push
    - git push -u origin <pkgname>-update

14. Create PR on GitHub
    - Don't forget to comment
    - PR name example: <pkgname>: update to <version>

15. Tools
    - [xtools](https://github.com/leahneukirchen/xtools)
    - [void-package-update-helper](https://github.com/ts-void/void-package-update-helper)