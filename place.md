[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage. [link](https://github.com/twbs/bootstrap/commit/8f0671adfb70a7037dfcecf84e584ae38fc89b27)


