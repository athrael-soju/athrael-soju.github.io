# athrael-soju.github.io

Sends links to the old Narwhal documentation address, `athrael-soju.github.io/Narwhal/...`, to the same page on [docs.narwhal-inference.com](https://docs.narwhal-inference.com/).

## Legacy documentation links

The 194 paths under `Narwhal/` cover the documentation tree immediately before the move (`d9301ed8b^` in narwhal-inference/Narwhal) and the aliases in [mkdocs.yml](https://github.com/narwhal-inference/Narwhal/blob/13c30dd57686aaba7bae1061aadbc4d1f5a47c28/mkdocs.yml). Each page points directly to a URL in the [current sitemap](https://docs.narwhal-inference.com/sitemap.xml) with a canonical link, immediate HTML refresh and visible link. JavaScript preserves query strings and fragments. The existing 404 page handles unknown paths.

Use a case-sensitive filesystem to edit this directory. Some old URLs differ only in case, and `Deploy/` and `deploy/` have different destinations. When a destination moves, update all references on the affected pages and check the new destination against the sitemap.
