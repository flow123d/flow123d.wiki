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
1. Make sure that all working branches are merged back.
2. Make the release branch with name X.Y.Z, possible patches should 
  derive its own branch.
3. STDOUT cleanup.
3. Update documentation. 
4. Update CHANGES, version.
5. Make sure that all builds run and are published on Bacula.
6. On Bacula, copy publish directory x.y.z to x.y.z_release.
7. Convert CHANGES.md and README.md to html, using e.g. pandoc tool:
    ```
    pandoc README.md -f markdown -t html -s -o README.html
    ```	
    or 'bin/md_convert.py'	

8. Remove html header, leave only contents of ```<body>```
9. Add Jekyll header, e.g.
    ```	
    ---
    title: Flow123d - Changes
    layout: page
    ---
    ```

5. Update the web: main.js, features, changes, readme
8. Check that all links work.
9. Upload to repository (publish)
1. Create release tag, eg. for release 1.8.2 (within 1.8.2 branch):

```
git tag -a release_1.8.2 -m "Release 1.8.2"
git push origin release_1.8.2
```


## Adding Description of New Flow123d Version 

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

