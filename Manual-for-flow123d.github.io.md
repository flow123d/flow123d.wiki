When you want to change content of http://flow123d.github.io (Homepage of Flo123d), then you have to clone git repository of this page:

```bash
git clone git@github.com:flow123d/flow123d.github.io.git
```

Then you can do edits of this page.

## Adding New Version

When you want to create pages for new release of Flow123d, then you have to do three things.

1. Create directory corresponding to new version. The best practice is to copy `night_builds` to e.g. `1.9.0`
2. Modify content of new directory
3. Modify file `javascripts/main.js` (add new item to array version). e.g.:

```javascript
var versions = [
  {
    "id": "1.9.0",
    "name": "Release - 1.9.0",
    "short_name": "1.9.0"
  }
]
```