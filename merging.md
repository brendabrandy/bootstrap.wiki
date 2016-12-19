[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


[comment]: 0cb6804b6953d8fce53fcfae065288fd826d1941

[2016-12-18 20:54:31] Mark Otto made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/index.html, /examples/hero.html, /lib/bootstrap.less, /lib/patterns.less, /lib/scaffolding.less, /Makefile, /README.md, /templates/fluid.html:  merging remote and recompiling [link](https://github.com/twbs/bootstrap/commit/0cb6804b6953d8fce53fcfae065288fd826d1941)


[comment]: 2fcb67777a238581cd9c649c5455ca78c8370926

[2016-12-18 20:58:30] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/css/docs.css, /docs/assets/img/browsers.png, /docs/index.html, /lib/patterns.less, /lib/scaffolding.less, /lib/type.less:  merging misc fixes to docs and css from other branch [link](https://github.com/twbs/bootstrap/commit/2fcb67777a238581cd9c649c5455ca78c8370926)


