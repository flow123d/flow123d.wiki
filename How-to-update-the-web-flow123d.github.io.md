Homepage uses [GitHub Pages](https://pages.github.com/). It means that we can use static generator called [Jekyll](http://jekyllrb.com/) and we do use it.

When you want to change content of [flow123d.github.io](http://flow123d.github.io) (Homepage of Flo123d), then you needn't to install anything, but it wise to follow this instruction. You have to have installed [Ruby](https://www.ruby-lang.org/en/), [Node.js](http://nodejs.org/) and [Bundler](http://bundler.io/). Ruby, Node.js and Bundler are usually part of Linux distributions. Thus it is not necessary to install them from source code in most cases. When you use fedora, then it is necessary to type following commands:

```bash
yum install nodejs ruby ruby-devel rubygem-bundler.noarch
```

When you have all required tools, then you have to type following commands:

```bash
git clone git@github.com:flow123d/flow123d.github.io.git
cd flow123d.github.io
bundle install
jekyll server --watch
```

Then you can open URL: http://localhost:4000 and see the same pages as at [flow123d.github.io](http://flow123d.github.io). When you change some some file, then Jekyll monitor all files and directories in current directory and it rebuilds web pages on the fly. When you are happy with result, you can commit and push changes to repository.

## General steps when publishing new release
### Release package for Linux/Windows platform
1. Make sure that all working branches are merged back.
2. Make the release branch with name X.Y.Z, possible patches should 
  derive its own branch.
3. STDOUT cleanup.
4. Update documentation. 
5. Update CHANGES.
6. Update version.
7. Make sure that all builds run and are published on Astra (`Projekty/Modelari/flow123d`)

   (possibly build release manually through Jenkins).
8. On Astra copy publish directory `docker-images/x.y.z` to `packages/x.y.z_tag/.

9. Checkout flow123d.github.io repository and go to `releases`.
10. Make a copy of previous version, rename properly, update `changes.md` and `readme.md`

    (copy from flow123d, but keep the the header)
   
    (you can get inspired by commit of previous version)
11. If changed, update also `features` and `readme`.
12. Update release list in `_data/releases.yml`.
13. Possibly check that all links work and push to flow123d.github.io repository.

14. Create release using GitHub (code->releases). Add name, release tag, doc, install files.

(compare older releases)

### Create module on Charon
1. Create directory, clone repository, set correct `config.cmake` for release.
2. Copy the following next to the repository folder.
```
install_version.sh
share/flow123d_bash_completion.sh
share/flow123d_modulefile_template
```
3. run `install_version.sh -h` to see further instruction and run this script

(all necessary module should be loaded, flow123d build, copy to `/afs/.ics.muni.cz/software/flow123d`)

4. if ok, follow the last instruction then check by
```
module avail
module load flow123d/x.y.z
flow123d --help
```


## Adding Description of New Flow123d Version [out of date]

When you want to create pages for new release of Flow123d, then you have to do three things.

1. Create directory corresponding to new version. The best practice is to copy `night_builds` to e.g. `1.9.0`
2. Modify content of new directory
3. Modify file `javascripts/main.js` (add new item to the beginning of array `versions`). e.g.:

```javascript
var versions = [
  {
    "id": "1.9.0",
    "name": "Release - 1.9.0",
    "short_name": "1.9.0"
  }
]
```

