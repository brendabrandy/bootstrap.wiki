[comment]: e67e3e9b19bde8161526e835c43f2e1b23368499

[2016-12-18 05:52:25] Chris Rebert made changes to /js/alert.js:  button.js: Set disabled property in addition to disabled attribute to preserve behavior under jQuery 3 This code ought to have used .prop instead of .attr in the first place, but we can Refs https://github.com/jquery/jquery-migrate/blob/3.0.0/warnings.md Refs [skip validator]


[comment]: e67e3e9b19bde8161526e835c43f2e1b23368499

[2016-12-18 05:52:25] Chris Rebert made changes to /js/alert.js:  button.js: Set disabled property in addition to disabled attribute to preserve behavior under jQuery 3 This code ought to have used .prop instead of .attr in the first place, but we can Refs https://github.com/jquery/jquery-migrate/blob/3.0.0/warnings.md Refs [skip validator]


[comment]: 63253aba88016adb7be9a9fc4565db7ca71b59bb

[0000-00-00 00:00:00] Chris Rebert made changes to /docs/_plugins/bugify.rb:  Port Add http://bugzil.la/1264125 to Wall of Browser Bugs Due to the lack of this feature in browsers, we currently have to implement an annoying setTimeout-based workaround, which adds an extra layer of complication and probably slightly impacts performance: https://github.com/twbs/bootstrap/blob/e391fcb953cc959ddd88fb676b68f49eef85ef06/js/src/util.js [ci skip]


[comment]: 63253aba88016adb7be9a9fc4565db7ca71b59bb

[0000-00-00 00:00:00] Chris Rebert made changes to /docs/_plugins/bugify.rb:  Port Add http://bugzil.la/1264125 to Wall of Browser Bugs Due to the lack of this feature in browsers, we currently have to implement an annoying setTimeout-based workaround, which adds an extra layer of complication and probably slightly impacts performance: https://github.com/twbs/bootstrap/blob/e391fcb953cc959ddd88fb676b68f49eef85ef06/js/src/util.js [ci skip]


[comment]: c46af16827e9cbbf42b14fccd4aa5fc668705638

[2016-12-18 05:53:01] Patrick H. Lauke made changes to /docs/_data/browser-bugs.yml:  Add aria-label and callout about labelling pagination components


[comment]: c46af16827e9cbbf42b14fccd4aa5fc668705638

[2016-12-18 05:53:01] Patrick H. Lauke made changes to /docs/_data/browser-bugs.yml:  Add aria-label and callout about labelling pagination components


[comment]: 0b39722c7c85bc492ad0ec0953c1b2449517ef9a

[2016-12-18 05:53:13] Chris Rebert made changes to /docs/assets/js/docs.min.js, /docs/assets/js/vendor/anchor.js, /docs/assets/js/vendor/anchor.min.js, /grunt/configBridge.json:  Port CONTRIBUTING.md: Prohibit +1 comments in favor of reactions Refs https://github.com/blog/2119-add-reactions-to-pull-requests-issues-and-comments Refs https://github.com/dear-github/dear-github/issues/141 [ci skip]


[comment]: 981a38f45852ca0a8fb62e1528061a0e1c6a87d4

[2016-12-18 05:53:27] Patrick H. Lauke made changes to /docs/_includes/getting-started/browser-device-support.html:  Add native title tooltip IE11/Edge bug to wall of browser bugs


[comment]: 50ce63b5e53ac4733d92a13b4a808e471722b57f

[2016-12-18 05:54:07] Chris Rebert made changes to /js/tests/unit/modal.js:  Add visual test for See also https://bugzilla.mozilla.org/show_bug.cgi?id=1228802


[comment]: c57a9b78de409eb4e929856482ed2a9f89df9f45

[2016-12-18 05:54:18] Chris Rebert made changes to /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap-theme.min.css.map, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /dist/css/bootstrap.min.css.map, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/css/docs.min.css.map, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap-theme.css, /docs/dist/css/bootstrap-theme.css.map, /docs/dist/css/bootstrap-theme.min.css, /docs/dist/css/bootstrap-theme.min.css.map, /docs/dist/css/bootstrap.css, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /docs/dist/css/bootstrap.min.css.map, /docs/dist/js/bootstrap.js, /docs/dist/js/bootstrap.min.js, /docs/_includes/js/buttons.html, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tooltip.js, /js/transition.js, /less/bootstrap.less, /less/theme.less, /package.js, /package.json, /README.md, /_config.yml:  Revert incorrect version number change in Stateful Button docs Erratum from 910400e8979f43d7d329edcaa29add03acb3d48b See https://github.com/twbs/bootstrap/commit/910400e8979f43d7d329edcaa29add03acb3d48b /fyi @mdo [skip sauce]


[comment]: ea7c23b6cefe416de9b185b09a60a4c32531e400

[2016-12-18 05:54:41] Chris Rebert made changes to /.gitignore, /.travis.yml, /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap-theme.min.css.map, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css.map, /docs/assets/css/docs.min.css, /docs/assets/css/docs.min.css.map, /docs/assets/js/customize.min.js, /docs/assets/js/docs.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap-theme.css.map, /docs/dist/css/bootstrap-theme.min.css.map, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css.map, /docs/_data/browser-bugs.yml, /docs/_includes/components/progress-bars.html, /docs/_includes/customizer-variables.html, /Gruntfile.js, /package.json, /README.md, /test-infra/npm-shrinkwrap.json:  Add http://wkbug.com/150715 to Wall of Browser Bugs [skip sauce] [skip validator]


[comment]: 15eeb872869142a2f4dd9573bf91f9776ec53ef2

[2016-12-18 05:54:50] jackzzjack made changes to /nuget/bootstrap.less.nuspec, /nuget/bootstrap.nuspec, /nuget/MyGet.ps1, /README.md:  Add Chinese


[comment]: d97bf25855b1811126621aba5d7477d52af5feeb

[2016-12-18 05:54:53] Chris Rebert made changes to /docs/assets/js/customize.min.js, /docs/assets/js/docs.min.js, /docs/examples/carousel/index.html, /docs/examples/jumbotron-narrow/index.html, /docs/examples/jumbotron/index.html, /docs/examples/justified-nav/index.html, /docs/examples/offcanvas/index.html, /docs/_includes/customizer-variables.html, /docs/_plugins/bridge.rb, /docs/_plugins/bugify.rb, /grunt/configBridge.json:  Add Wall of Browser Bugs entry for Safari related to https://bugs.webkit.org/show_bug.cgi?id=149935 [skip sauce]


[comment]: 700966253ab3c9fa66d0ac3844e79e88d62f75d8

[2016-12-18 05:54:56] Chris Rebert made changes to /docs/assets/css/ie10-viewport-bug-workaround.css, /docs/_includes/header.html, /Gruntfile.js:  Add CSS portion of IE10 viewport bug workaround to examples Fixes


[comment]: 2c4e2fdd6db299a44ec6df5560a5a4032467394b

[2016-12-18 05:55:21] Chris Rebert made changes to /.travis.yml, /less/carousel.less:  Add Wall of Browser Bugs entry for Refs http://wkbug.com/148061 Refs http://openradar.me/22299624 Closes [skip sauce]


[comment]: 253619882f0b641d827acd6b49091601f2374bd0

[2016-12-18 05:55:30] Mark Otto made changes to /docs/_includes/getting-started/examples.html:  Merge pull request Move help block docs up page, add


[comment]: abdf41f5f3ad682e57a60f662e7a6ed56b4e3e54

[2016-12-18 05:55:39] XhmikosR made changes to /dist/css/bootstrap-theme.min.css.map, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /dist/css/bootstrap.min.css.map, /docs/assets/css/docs.min.css, /docs/assets/css/docs.min.css.map, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap-theme.min.css, /docs/dist/css/bootstrap-theme.min.css.map, /docs/dist/css/bootstrap.css, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /docs/dist/css/bootstrap.min.css.map, /package.json, /test-infra/npm-shrinkwrap.json:  Add a local jQuery fallback. Shouldn


[comment]: d24559df206a9110208d9a046a19d8717d596116

[2016-12-18 05:55:44] Chris Rebert made changes to /package.js:  Add Wall of Browser Bugs entry for Closes Refs http://wkbug.com/147284 Refs http://openradar.appspot.com/21993128 [skip sauce]


[comment]: 4f83f3f5a290085d57d197c6c430129cb76930f1

[2016-12-18 05:55:48] Chris Rebert made changes to /docs/_includes/components/input-groups.html, /less/mixins/buttons.less:  Add Wall of Browser Bugs entry for [skip sauce]


[comment]: cb7f569262acaf5d0d6c001146855eb595ffdd20

[2016-12-18 05:55:51] adammacias made changes to /CHANGELOG.md:  Add Brazilian Portuguese to list of docs translations Closes [skip sauce]


[comment]: a45d572407268e04003dd5352a51449d3dd3e3d5

[2016-12-18 05:55:59] Chris Rebert made changes to /dist/css/bootstrap-theme.min.css.map, /dist/css/bootstrap.min.css.map:  Add Wall of Browser Bugs entry for Closes [skip sauce]


[comment]: f6e7fc9309d83790c61fc4d86f13a56e6e1eca5c

[2016-12-18 05:56:16] Zlatan Vasović made changes to /Gruntfile.js:  Add Slack link to


[comment]: 7278bed86f7e740a0f5e1a8d64d08c75c1590942

[2016-12-18 05:56:59] Timothy Gu made changes to /docs/_includes/customizer-variables.html, /less/type.less, /less/variables.less:  Adjust Carbon Ads margin on -xs The .container that immediately surrounds .carbonad has a padding of 15px, not 30px. Fixes


[comment]: 7b23005f58d3128ce08d5327f4e5c19e678d86bb

[2016-12-18 05:57:07] Supergibbs made changes to /docs/_includes/js/modal.html:  Clarified documentation about input groups and added an example of multiple buttons


[comment]: a6950ce27661b74970c01f8280fb369136d2888e

[2016-12-18 05:57:20] Quy Ton made changes to /docs/examples/screenshots/blog.jpg, /docs/examples/screenshots/cover.jpg, /docs/examples/screenshots/dashboard.jpg, /docs/examples/screenshots/equal-height-columns.jpg, /docs/examples/screenshots/jumbotron.jpg, /docs/examples/screenshots/navbar-static.jpg, /docs/examples/screenshots/offcanvas.jpg, /docs/examples/screenshots/sign-in.jpg, /docs/examples/screenshots/starter-template.jpg, /docs/examples/screenshots/sticky-footer.jpg, /docs/examples/screenshots/theme.jpg:  Add .media-object in docs


[comment]: c1885ef58b1c1dfcc3948c42da1053a13db9de46

[2016-12-18 05:57:36] Peter Blazejewicz made changes to /less/carousel.less:  Add CSS source maps reference to docs. Closes - update distribution file list with relevant files - add a short reference to CSS source map purpose - add link to Google Chrome developer network article


[comment]: ede9cf00371d9e48e805b22b24e5aa11fc08083f

[2016-12-18 05:57:42] Chris Rebert made changes to /.travis.yml, /CONTRIBUTING.md, /dist/css/bootstrap.css.map, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/css/src/docs.css, /docs/_data/browser-bugs.yml, /docs/_includes/footer.html, /docs/_includes/js/affix.html, /docs/_includes/js/alerts.html, /docs/_includes/js/carousel.html, /docs/_includes/js/collapse.html, /docs/_includes/js/dropdowns.html, /docs/_includes/js/modal.html, /docs/_includes/js/popovers.html, /docs/_includes/js/scrollspy.html, /docs/_includes/js/tabs.html, /docs/_includes/js/tooltips.html, /Gruntfile.js, /js/tests/unit/affix.js, /README.md:  Merge pull request add documenting in MDN as a step in browser bug handling process


[comment]: 8a4757dfb09438407ffd3b989db4e0f421a7c46e

[2016-12-18 05:57:44] Chris Rebert made changes to /docs/_data/browser-bugs.yml, /docs/_includes/components/media.html:  add documenting in MDN as a step in browser bug handling process [skip sauce] [skip validator]


[comment]: 6e9d4e69077ddac730f65792469bdd8491315ad0

[2016-12-18 05:57:45] Chris Rebert made changes to /docs/_includes/components/media.html:  add Apple Safari Radar entry for


[comment]: 36b4f90f250b96390f10057ba5b1312367fafe8c

[2016-12-18 05:57:56] Nick O made changes to /js/tests/unit/affix.js:  Fixes affix-top class not applying Use scrollTop instead of colliderTop which uses the elements offset This issue can be replicated by using a navbar-fixed-top and applying relevant padding to the body. the body does not encounter this issue Fixes Closes


[comment]: 0ada807ce6b99b95ce159a6b236309ab0ac425b3

[2016-12-18 05:58:04] hillai made changes to /js/carousel.js:  Add modal autofocus example


[comment]: db4e5efb8f1ddf1720f20440bdc1e050f98e78e0

[2016-12-18 05:58:12] Patrick H. Lauke made changes to /docs/examples/carousel/index.html, /docs/examples/dashboard/index.html, /docs/examples/jumbotron/index.html, /docs/examples/justified-nav/index.html, /docs/examples/navbar-fixed-top/index.html, /docs/examples/navbar-static-top/index.html, /docs/examples/navbar/index.html, /docs/examples/non-responsive/index.html, /docs/examples/offcanvas/index.html, /docs/examples/starter-template/index.html, /docs/examples/sticky-footer-navbar/index.html, /docs/examples/theme/index.html, /docs/_includes/components/navbar.html, /docs/_includes/js/dropdowns.html, /docs/_includes/js/scrollspy.html, /docs/_includes/nav/main.html:  Fixes to scope as discssued in https://github.com/twbs/bootstrap/issues/15117 - added - made sure row headers are actual - removed - simplified table examples with case we would need full-on sure each table cell has an explicit association with the related header cells - overkill, in my opinion - one table


[comment]: 806490499a9c204071cae322cfbc6a47caed8c02

[2016-12-18 05:58:26] Chris Rebert made changes to /docs/assets/css/src/docs.css, /docs/_includes/getting-started/browser-device-support.html, /docs/_includes/js/affix.html, /docs/_includes/js/alerts.html, /docs/_includes/js/carousel.html, /docs/_includes/js/collapse.html, /docs/_includes/js/dropdowns.html, /docs/_includes/js/modal.html, /docs/_includes/js/popovers.html, /docs/_includes/js/scrollspy.html, /docs/_includes/js/tabs.html, /docs/_includes/js/tooltips.html:  Merge pull request add link to MDN docs regarding iOS Safari element clickability


[comment]: 82eaefcd43fd6b10bda9c9b3f0d3b1cceb508c74

[2016-12-18 05:58:27] Chris Rebert made changes to /docs/_includes/getting-started/community.html:  add link to MDN docs regarding iOS Safari element clickability


[comment]: 84dcd226df93e604e7e9aa34692744d630250920

[2016-12-18 05:58:30] Chris Rebert made changes to /bower.json, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/assets/js/src/customizer.js, /docs/dist/css/bootstrap-theme.css, /docs/dist/css/bootstrap-theme.min.css, /docs/dist/css/bootstrap.css, /docs/dist/css/bootstrap.min.css, /docs/dist/js/bootstrap.js, /docs/dist/js/bootstrap.min.js, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tooltip.js, /js/transition.js, /package.json, /README.md, /test-infra/npm-shrinkwrap.json, /_config.yml:  Merge pull request JS docs: add Options, Methods, Events subsections to nav sidebar


[comment]: 1211a8155e9357ddd747f7ecba800e460e72465d

[2016-12-18 05:58:36] Chris Rebert made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap.css, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /docs/dist/js/bootstrap.js, /docs/dist/js/bootstrap.min.js:  JS docs: add Options, Methods, Events subsections to nav sidebar


[comment]: 125945eb9058ad8db1f3843259ee9aa73e9bec5f

[2016-12-18 05:58:39] Chris Rebert made changes to /docs/_includes/js/popovers.html, /docs/_includes/js/scrollspy.html:  add missing dots to .sr-only class mentions, for consistency w/ rest of docs


[comment]: 9391ef207ff05f28e3952afdb92639c02b5920f5

[2016-12-18 05:58:53] Patrick H. Lauke made changes to /docs/_includes/css/forms.html, /docs/_includes/js/carousel.html:  aria-hidden added to some stray glyphicons plus minor tweak to customizer


[comment]: 19520d46208161eb83cb5201ee8bac526483fe74

[2016-12-18 05:59:01] Patrick H. Lauke made changes to /docs/about.html:  Add aria-hidden to icons in about page


[comment]: eb74d8c86399d41673b9aa0052c70582b13bd714

[2016-12-18 05:59:06] Patrick H. Lauke made changes to /.travis.yml, /README.md:  Accessibility tweaks and explanation for glyphicons - add aria-hidden=true to avoid SRs unintentionally reading out the Unicode character http://www.filamentgroup.com/lab/bulletproof_icon_fonts.html - callout with advice on accessible icon usage - replaced sr-only text in examples with aria-label - additional example of icon used to convey meaning non-interactive control


[comment]: e55feacf5be152694205b14491ad626537756314

[2016-12-18 05:59:32] Jayanth Koushik made changes to /docs/_plugins/bugify.rb:  Add initialization examples to tooltip and popover Opt-in functionality callouts Fixes Closes


[comment]: 08b0c373b54a88648ee88f2249e2ad5e4ae186fe

[2016-12-18 05:59:43] Chris Rebert made changes to /CONTRIBUTING.md:  Add Wall of Browser Bugs entry for Closes [skip sauce]


[comment]: be7402f0d0876dbc9d4c4bd5d41d9202ae46f88d

[2016-12-18 05:59:52] Chris Rebert made changes to /less/mixins/grid-framework.less:  Add Wall of Browser Bugs entry for Closes


[comment]: 850a9a0250b6693293ce20195b4fe8ce3964e392

[2016-12-18 05:59:53] Chris Rebert made changes to /bower.json, /composer.json, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/assets/js/src/customizer.js, /docs/dist/css/bootstrap-theme.css, /docs/dist/css/bootstrap-theme.min.css, /docs/dist/css/bootstrap.css, /docs/dist/css/bootstrap.min.css, /docs/dist/js/bootstrap.js, /docs/dist/js/bootstrap.min.js, /docs/_data/showcase.yml, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tooltip.js, /js/transition.js, /package.json, /README.md, /test-infra/npm-shrinkwrap.json, /_config.yml:  Add Wall of Browser Bugs entry for Closes


[comment]: 3fe6a04b903cae7592c26b6bb766c0714b991c0e

[2016-12-18 06:00:11] Chris Rebert made changes to /dist/css/bootstrap.css.map, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap.css.map, /docs/_includes/customizer-variables.html:  Add WebKit bug for [skip sauce]


[comment]: a7fd40950bb08ff09a0ded2778a7298136403a5f

[2016-12-18 06:00:23] Chris Rebert made changes to /README.md:  Add Closes [skip sauce]


[comment]: 4f6aeaa6347725436296131c4d2b059243390a04

[2016-12-18 06:00:24] Mark Otto made changes to /docs/_includes/header.html, /_config.yml:  Add labels explanation to readme


[comment]: eab6d3ead83446cfa383b3e00b289a96b8a354e8

[2016-12-18 06:01:15] Chris Rebert made changes to /docs/assets/js/ie-emulation-modes-warning.js:  add IE warning scripts to linter config


[comment]: d4728b8c6dfb06b9e65d3ec31f8c7d3fe34b7c75

[2016-12-18 06:01:18] Chris Rebert made changes to /docs/_includes/js/carousel.html:  add script to warn folks trying to test old IE using IE


[comment]: fe11ac77a26ab321bb6648d557a15416bab1d74e

[2016-12-18 06:01:21] Mark Otto made changes to /docs/migration.html, /docs/_includes/js/popovers.html, /docs/_includes/js/tooltips.html:  Merge pull request add IE10 viewport bug workaround to examples


[comment]: f6f74b5445fc2961d38d4432ec3eed61b12cb027

[2016-12-18 06:01:40] Quy Ton made changes to /.travis.yml, /bower.json, /composer.json, /dist/css/bootstrap-rtl.css, /dist/css/bootstrap-rtl.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/brand/bootstrap-outline.svg, /docs/assets/brand/bootstrap-punchout.svg, /docs/assets/brand/bootstrap-solid.svg, /docs/assets/css/src/docs.css, /docs/assets/css/src/pygments-manni.css, /docs/assets/css/_src/docs.css, /docs/assets/css/_src/pygments-manni.css, /docs/assets/js/customize.min.js, /docs/assets/js/docs.min.js, /docs/assets/js/ie8-responsive-file-warning.js, /docs/assets/js/raw-files.min.js, /docs/assets/js/src/application.js, /docs/assets/js/src/customizer.js, /docs/assets/js/src/ie8-responsive-file-warning.js, /docs/assets/js/vendor/Blob.js, /docs/assets/js/vendor/FileSaver.js, /docs/assets/js/vendor/holder.js, /docs/assets/js/vendor/jszip.min.js, /docs/assets/js/vendor/less.min.js, /docs/assets/js/vendor/uglify.min.js, /docs/assets/js/_src/application.js, /docs/assets/js/_src/customizer.js, /docs/assets/js/_vendor/blob.js, /docs/assets/js/_vendor/filesaver.js, /docs/assets/js/_vendor/holder.js, /docs/assets/js/_vendor/jszip.min.js, /docs/assets/js/_vendor/less.min.js, /docs/assets/js/_vendor/uglify.min.js, /docs/browser-bugs.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/dist/css/bootstrap-rtl.min.css, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /docs/dist/js/bootstrap.min.js, /docs/examples/blog/index.html, /docs/examples/carousel/index.html, /docs/examples/cover/index.html, /docs/examples/dashboard/index.html, /docs/examples/equal-height-columns/equal-height-columns.css, /docs/examples/equal-height-columns/index.html, /docs/examples/grid/grid.css, /docs/examples/grid/index.html, /docs/examples/jumbotron-narrow/index.html, /docs/examples/jumbotron/index.html, /docs/examples/justified-nav/index.html, /docs/examples/justified-nav/justified-nav.css, /docs/examples/navbar-fixed-top/index.html, /docs/examples/navbar-static-top/index.html, /docs/examples/navbar/index.html, /docs/examples/non-responsive/index.html, /docs/examples/offcanvas/index.html, /docs/examples/offcanvas/offcanvas.js, /docs/examples/rtl/index.html, /docs/examples/screenshots/equal-height-columns.jpg, /docs/examples/signin/index.html, /docs/examples/starter-template/index.html, /docs/examples/sticky-footer-navbar/index.html, /docs/examples/sticky-footer/index.html, /docs/examples/theme/index.html, /docs/examples/tooltip-viewport/index.html, /docs/examples/tooltip-viewport/tooltip-viewport.css, /docs/examples/tooltip-viewport/tooltip-viewport.js, /docs/getting-started.html, /docs/index.html, /docs/jade/customizer-nav.jade, /docs/jade/customizer-variables.jade, /docs/javascript.html, /docs/migration.html, /docs/sitemap.xml, /docs/_data/translations.yml, /docs/_includes/components/alerts.html, /docs/_includes/components/badges.html, /docs/_includes/components/breadcrumbs.html, /docs/_includes/components/button-dropdowns.html, /docs/_includes/components/button-groups.html, /docs/_includes/components/dropdowns.html, /docs/_includes/components/glyphicons.html, /docs/_includes/components/input-groups.html, /docs/_includes/components/jumbotron.html, /docs/_includes/components/labels.html, /docs/_includes/components/list-group.html, /docs/_includes/components/media.html, /docs/_includes/components/navbar.html, /docs/_includes/components/navs.html, /docs/_includes/components/page-header.html, /docs/_includes/components/pagination.html, /docs/_includes/components/panels.html, /docs/_includes/components/progress-bars.html, /docs/_includes/components/responsive-embed.html, /docs/_includes/components/thumbnails.html, /docs/_includes/components/wells.html, /docs/_includes/css/buttons.html, /docs/_includes/css/code.html, /docs/_includes/css/forms.html, /docs/_includes/css/grid.html, /docs/_includes/css/helpers.html, /docs/_includes/css/images.html, /docs/_includes/css/less.html, /docs/_includes/css/overview.html, /docs/_includes/css/responsive-utilities.html, /docs/_includes/css/rtl.html, /docs/_includes/css/sass.html, /docs/_includes/css/tables.html, /docs/_includes/css/type.html, /docs/_includes/customizer-variables.html, /docs/_includes/getting-started/accessibility.html, /docs/_includes/getting-started/browser-device-support.html, /docs/_includes/getting-started/community.html, /docs/_includes/getting-started/disabling-responsiveness.html, /docs/_includes/getting-started/download.html, /docs/_includes/getting-started/examples.html, /docs/_includes/getting-started/license.html, /docs/_includes/getting-started/template.html, /docs/_includes/getting-started/third-party-support.html, /docs/_includes/getting-started/translations.html, /docs/_includes/getting-started/whats-included.html, /docs/_includes/header.html, /docs/_includes/js/affix.html, /docs/_includes/js/alerts.html, /docs/_includes/js/buttons.html, /docs/_includes/js/carousel.html, /docs/_includes/js/collapse.html, /docs/_includes/js/dropdowns.html, /docs/_includes/js/modal.html, /docs/_includes/js/overview.html, /docs/_includes/js/popovers.html, /docs/_includes/js/scrollspy.html, /docs/_includes/js/tabs.html, /docs/_includes/js/tooltips.html, /docs/_includes/js/transitions.html, /docs/_includes/nav-about.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/nav-migration.html, /docs/_includes/nav/about.html, /docs/_includes/nav/components.html, /docs/_includes/nav/css.html, /docs/_includes/nav/customize.html, /docs/_includes/nav/getting-started.html, /docs/_includes/nav/javascript.html, /docs/_includes/nav/main.html, /docs/_includes/nav/migration.html, /docs/_jade/customizer-nav.jade, /docs/_jade/customizer-variables.jade, /docs/_layouts/default.html, /docs/_layouts/home.html, /grunt/.jshintrc, /grunt/bs-glyphicons-data-generator.js, /grunt/bs-lessdoc-parser.js, /grunt/bs-raw-files-generator.js, /grunt/sauce_browsers.yml, /Gruntfile.js, /js/.jscsrc, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tests/index.html, /js/tests/unit/affix.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tooltip.js, /js/tests/vendor/jquery.js, /js/tests/vendor/jquery.min.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /less/carousel.less, /less/dropdowns.less, /less/forms.less, /less/mixins/buttons.less, /less/mixins/forms.less, /less/mixins/table-row.less, /less/modals.less, /less/normalize.less, /less/variables.less, /package.json, /README.md, /test-infra/npm-shrinkwrap.canonical.json, /test-infra/S3Cachefile.json, /test-infra/s3_cache.py, /test-infra/sauce_browsers.yml, /test-infra/uncached-npm-install.sh, /_config.yml:  Add missing word.


[comment]: f66a747615c5216b8cd81c699149f993e8f28608

[0000-00-00 00:00:00] Chris Rebert made changes to /js/tests/unit/carousel.js:  add unit tests for Carousel slid events


[comment]: d971ddb730c5577bd533e7c598e2990c128b1265

[2016-12-18 06:02:05] Chris Rebert made changes to /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs/assets/js/customize.min.js, /docs/assets/js/docs.min.js, /docs/assets/js/ie10-viewport-bug-workaround.js, /docs/assets/js/raw-files.min.js, /docs/assets/js/_src/application.js, /docs/assets/js/_src/customizer.js, /docs/assets/js/_vendor/uglify.min.js, /docs/dist/js/bootstrap.min.js, /docs/examples/blog/index.html, /docs/examples/carousel/index.html, /docs/examples/cover/index.html, /docs/examples/dashboard/index.html, /docs/examples/equal-height-columns/index.html, /docs/examples/grid/index.html, /docs/examples/jumbotron-narrow/index.html, /docs/examples/jumbotron/index.html, /docs/examples/justified-nav/index.html, /docs/examples/navbar-fixed-top/index.html, /docs/examples/navbar-static-top/index.html, /docs/examples/navbar/index.html, /docs/examples/non-responsive/index.html, /docs/examples/offcanvas/index.html, /docs/examples/rtl/index.html, /docs/examples/signin/index.html, /docs/examples/starter-template/index.html, /docs/examples/sticky-footer-navbar/index.html, /docs/examples/sticky-footer/index.html, /docs/examples/theme/index.html, /docs/examples/tooltip-viewport/index.html, /docs/_includes/header.html:  add missing operators to some JSCS rules that we already comply with


[comment]: 448086f95a9114fb9ad96b76c5fc7b12a6fc51fd

[2016-12-18 06:02:10] Chris Rebert made changes to /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/assets/js/_src/customizer.js, /docs/assets/js/_vendor/uglify.min.js:  add IE10 viewport bug workaround to examples Closes


[comment]: ca45998fc9ac6ea2d83c32dfe590d2f76d37db0d

[2016-12-18 06:02:20] jackson made changes to /docs/_includes/css/helpers.html, /js/collapse.js, /js/dropdown.js:  Fixed typo and added leading space


[comment]: 458cb6944beb7bfa65c12c6b20387757969617ba

[2016-12-18 06:02:24] Sean Dwyer made changes to /bower.json, /less/forms.less:  Add documentation for using optional icons with sr-only labels


[comment]: 55336e6a9e93d8861c68d7df67ecea3a33efccbf

[2016-12-18 06:02:25] The Big Red Geek made changes to /less/forms.less:  added bower reference to main less file


[comment]: 2c16b3151c3054381c97e9f9e7ab7dea3dcdbefd

[2016-12-18 06:02:28] XhmikosR made changes to /docs/assets/js/_src/customizer.js:  Add the license header in the non minified build too.


[comment]: 7950c0ff0ae216fbcb7f24f3fd93eae34ba6b4a6

[2016-12-18 06:02:29] XhmikosR made changes to /docs/assets/js/_src/customizer.js, /docs/assets/js/_vendor/uglify.min.js:  Add the jquery check in customizer


[comment]: 3424195e64f25993c202db9582035f5999bc01d9

[2016-12-18 06:02:35] Mark Otto made changes to /docs/examples/equal-height-columns/equal-height-columns.css, /docs/examples/equal-height-columns/index.html, /docs/_includes/getting-started/examples.html:  add screenshot


[comment]: 9c7e86be994145b06ddfa2c6d184da3d63bb596b

[2016-12-18 06:02:49] Chris Rebert made changes to /dist/css/bootstrap-rtl.css, /dist/css/bootstrap-rtl.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap-rtl.min.css, /docs/dist/css/bootstrap.min.css, /test-infra/npm-shrinkwrap.canonical.json:  add timing logic+output to s3_cache.py


[comment]: 26f6807a3d0f2c72907379087f5f8358c87b030e

[2016-12-18 06:02:57] Chris Rebert made changes to /docs/_includes/getting-started/browser-device-support.html, /less/carousel.less:  Add comments in carousel.js to clarify that slid is not a typo Addresses


[comment]: 158b491f26ed2b4cfec77cabc042f1004fc77507

[2016-12-18 06:02:58] Chris Rebert made changes to /docs/_includes/getting-started/browser-device-support.html, /less/carousel.less:  Merge pull request add document ready jQuery wrapper in Android Browser workaround


[comment]: e59da022308c613deae3091723d5517bdaee9e43

[2016-12-18 06:02:59] Chris Rebert made changes to /grunt/sauce_browsers.yml:  add document ready jQuery wrapper in Android Browser workaround


[comment]: b57396944a39b21571848728b6ad479cd50537cd

[2016-12-18 06:03:11] Chris Rebert made changes to /docs/customize.html, /docs/index.html, /docs/_includes/getting-started/download.html, /docs/_includes/nav/main.html:  Add equal-height grid columns as an experimental example. Based on @pete-otaqui


[comment]: 98bddd8904f2d745ad16d8bd591a0771577bf414

[2016-12-18 06:03:12] Chris Rebert made changes to /Gruntfile.js:  Add TOC entry for Third-party libraries callout section to JS docs


[comment]: 298427c0e43f250cf3cd782f342597cb6ba2d269

[2016-12-18 06:03:48] Zlatan Vasović made changes to /docs/assets/css/src/docs.css, /docs/assets/css/src/pygments-manni.css, /docs/assets/css/_src/docs.css, /docs/assets/css/_src/pygments-manni.css, /docs/assets/js/src/application.js, /docs/assets/js/src/customizer.js, /docs/assets/js/vendor/Blob.js, /docs/assets/js/vendor/FileSaver.js, /docs/assets/js/vendor/holder.js, /docs/assets/js/vendor/jszip.min.js, /docs/assets/js/vendor/less.min.js, /docs/assets/js/vendor/uglify.min.js, /docs/assets/js/_src/application.js, /docs/assets/js/_src/customizer.js, /docs/assets/js/_vendor/blob.js, /docs/assets/js/_vendor/filesaver.js, /docs/assets/js/_vendor/holder.js, /docs/assets/js/_vendor/jszip.min.js, /docs/assets/js/_vendor/less.min.js, /docs/assets/js/_vendor/uglify.min.js, /docs/jade/customizer-nav.jade, /docs/jade/customizer-variables.jade, /docs/_jade/customizer-nav.jade, /docs/_jade/customizer-variables.jade, /Gruntfile.js, /js/popover.js, /js/tests/unit/popover.js, /_config.yml:  Add


[comment]: 674b41dd632d4911d291a593a23a5563a1a67811

[2016-12-18 06:03:51] Stefan Neculai made changes to /js/popover.js:  Add test for popover.


[comment]: cfb7093dc090c73e4d1dfa7c5ddac31e4f6b1c50

[2016-12-18 06:03:53] XhmikosR made changes to /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js:  tests/index.html: add missing


[comment]: 8534e12523c7156b53e76393cc8d016ffdcf5b4f

[2016-12-18 06:04:01] Ben Ogle made changes to /grunt/bs-lessdoc-parser.js:  Add tooltip


[comment]: 86dfcd1a96396fba1e65d9ffad3c34a5d8dc41a6

[2016-12-18 06:04:09] Zlatan Vasović made changes to /grunt/bs-raw-files-generator.js, /Gruntfile.js:  Add build-glyphicons-data log Closes


[comment]: 17812b450cfd7a0b6b0dcdb874f09fa2cf43768c

[2016-12-18 06:04:34] Zlatan Vasović made changes to /dist/css/bootstrap.css, /docs/javascript.html, /less/carousel.less:  Add missing blank line


[comment]: 74eb4882c07bf01827752f32acd3bb8eec02dcb0

[2016-12-18 06:04:37] Zlatan Vasović made changes to /js/tooltip.js:  Add Bower package description


[comment]: b50d4a176feb8a8a9ac0e31a64fc218dcf9769a2

[2016-12-18 06:04:37] Chris Rebert made changes to /js/scrollspy.js:  Merge pull request add role=tooltip to tooltips by default to improve accessibility


[comment]: b136d42ba5b9f5e181954bb3ff719552b7d2e228

[2016-12-18 06:04:43] Mark Otto made changes to /Gruntfile.js:  Merge pull request add role=alert to Alert examples, to improve accessibility


[comment]: 1a417357ad19e5797bb338cca7de9bd8b7dbabc6

[2016-12-18 06:05:06] Zlatan Vasović made changes to /dist/css/bootstrap-rtl.css, /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/dist/css/bootstrap-theme.css.map, /docs/dist/css/bootstrap.css.map, /js/tests/unit/phantom.js, /less/button-groups.less, /less/carousel.less, /less/mixins.less, /less/mixins/alerts.less, /less/mixins/background-variant.less, /less/mixins/border-radius.less, /less/mixins/buttons.less, /less/mixins/center-block.less, /less/mixins/clearfix.less, /less/mixins/forms.less, /less/mixins/gradients.less, /less/mixins/grid-framework.less, /less/mixins/grid.less, /less/mixins/hide-text.less, /less/mixins/image.less, /less/mixins/labels.less, /less/mixins/list-group.less, /less/mixins/nav-divider.less, /less/mixins/nav-vertical-align.less, /less/mixins/opacity.less, /less/mixins/pagination.less, /less/mixins/panels.less, /less/mixins/progress-bar.less, /less/mixins/reset-filter.less, /less/mixins/resize.less, /less/mixins/responsive-visibility.less, /less/mixins/size.less, /less/mixins/tab-focus.less, /less/mixins/table-row.less, /less/mixins/text-emphasis.less, /less/mixins/text-overflow.less, /less/mixins/vendor-prefixes.less, /less/modals.less, /less/navbar.less, /README.md:  Add missing customizer comment


[comment]: 38d0908aff17ca461dca262aa34973c356499fef

[2016-12-18 06:05:24] mrmrs made changes to /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap.css.map, /docs/assets/js/customize.min.js, /docs/dist/css/bootstrap-theme.css.map, /docs/dist/css/bootstrap.css.map, /less/mixins/alerts.less, /less/mixins/border-radius.less, /less/mixins/buttons.less, /less/mixins/center-block.less, /less/mixins/forms.less, /less/mixins/gradients.less, /less/mixins/grid.less, /less/mixins/hide-text.less, /less/mixins/labels.less, /less/mixins/list-group.less, /less/mixins/nav-divider.less, /less/mixins/nav-vertical-align.less, /less/mixins/opacity.less, /less/mixins/pagination.less, /less/mixins/panels.less, /less/mixins/reset-filter.less, /less/mixins/resize.less, /less/mixins/responsive-visibility.less, /less/mixins/tab-focus.less, /less/mixins/text-emphasis.less, /less/mixins/text-overflow.less, /less/mixins/vendor-prefixes.less:  Add recompiled assets after nuking toc in mixins.less.


[comment]: b0bc9ef8152bd5b7fa46501414c0ce4a99b8d3d8

[2016-12-18 06:05:27] mrmrs made changes to /dist/css/bootstrap-rtl.css, /dist/css/bootstrap-rtl.min.css, /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /docs/assets/css/docs.min.css, /docs/assets/css/src/docs.css, /docs/assets/js/customize.min.js, /docs/assets/js/raw-files.min.js, /docs/css.html, /docs/dist/css/bootstrap-rtl.min.css, /docs/dist/css/bootstrap-theme.css.map, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /less/mixins.less, /less/mixins/alerts.less, /less/mixins/background-variant.less, /less/mixins/border-radius.less, /less/mixins/buttons.less, /less/mixins/center-block.less, /less/mixins/clearfix.less, /less/mixins/forms.less, /less/mixins/gradients.less, /less/mixins/grid-framework.less, /less/mixins/grid.less, /less/mixins/hide-text.less, /less/mixins/image.less, /less/mixins/labels.less, /less/mixins/list-group.less, /less/mixins/nav-divider.less, /less/mixins/nav-vertical-align.less, /less/mixins/opacity.less, /less/mixins/pagination.less, /less/mixins/panels.less, /less/mixins/progress-bar.less, /less/mixins/reset-filter.less, /less/mixins/resize.less, /less/mixins/responsive-visibility.less, /less/mixins/size.less, /less/mixins/tab-focus.less, /less/mixins/table-row.less, /less/mixins/text-emphasis.less, /less/mixins/text-overflow.less, /less/mixins/vendor-prefixes.less, /less/navbar.less, /less/responsive-utilities.less, /test-infra/npm-shrinkwrap.canonical.json:  Add consistent newline at end of files in less/mixins


[comment]: aa8b1543be2b082320f9342c4226c3cda417b33e

[2016-12-18 06:05:44] Chris Rebert made changes to /CONTRIBUTING.md:  add WCAG color guideline to CONTRIBUTING.md


[comment]: 2f26eaea5be499cbd42f2766e596bef59979cd23

[2016-12-18 06:05:44] Chris Rebert made changes to /CONTRIBUTING.md:  add WAI-ARIA guideline to CONTRIBUTING.md


[comment]: 11a22fb615685c1df398297c15ad2d16e65a094b

[2016-12-18 06:05:50] Mark Otto made changes to /browserstack.json, /docs/getting-started.html, /docs/_includes/nav-getting-started.html:  Merge pull request add note about printer viewport weirdness


[comment]: 6d08763136599c405cbfaaafdf86c088e441a416

[2016-12-18 06:05:51] Chris Rebert made changes to /browserstack.json:  add docs note to address


[comment]: 06dcf9136445b29018dc107a9cbfc60d8e947004

[2016-12-18 06:05:56] Mark Otto made changes to /dist/css/bootstrap.css, /docs/about.html, /less/print.less:  Merge pull request add @navbar-collapse-max-height Less variable


[comment]: 9e8afcc6616546d38204d5b8da96ed1126aa0ea8

[2016-12-18 06:06:36] Quy Ton made changes to /README.md:  Add table


[comment]: 2115ac525b076f32003c28272703f4e279ab2f46

[2016-12-18 06:06:40] Mark Otto made changes to /less/mixins.less, /less/type.less:  Run grunt dist after adding


[comment]: 4bd6a52562c48d6d798bcbe427e08ad306889b4a

[2016-12-18 06:07:09] fat made changes to /js/tests/unit/tooltip.js:  add missing paren


[comment]: 2bdf99fcc188909979280798e1e6bb4f11e20334

[2016-12-18 06:07:15] Rahul Nawani made changes to /docs/about.html, /docs/assets/css/docs.css, /docs/assets/css/pack.min.css, /docs/components.html, /docs/getting-started.html, /docs/_includes/footer.html, /docs/_includes/nav-about.html, /docs/_includes/nav-getting-started.html, /docs/_layouts/default.html, /docs/_layouts/home.html, /Gruntfile.js, /package.json, /README.md, /_config.yml:  add debug for browserstack-runner


[comment]: 9bd597901382732285be1b92f8202f07e8db8da2

[2016-12-18 06:07:20] Mark Otto made changes to /docs/about.html:  Merge pull request add link to Sass CONTRIBUTING file in the About page


[comment]: a624981ef334c64adf5df829f02cda95528782f1

[2016-12-18 06:07:22] Chris Rebert made changes to /docs/_layouts/default.html, /docs/_layouts/home.html:  add link to Sass CONTRIBUTING file in the About page


[comment]: 8dc1d00dd49786bb0cb748aed95a3499d9907cb7

[2016-12-18 06:07:26] Chris Rebert made changes to /README.md, /_config.yml:  add a couple commas


[comment]: edb221a20ceabebd427e27d0432e94a227717217

[2016-12-18 06:07:42] Ben Ogle made changes to /docs/assets/js/raw-files.js, /docs/assets/js/uglify.js, /docs/assets/js/uglify.min.js, /docs/grunt/bs-lessdoc-parser.js, /docs/grunt/bs-raw-files-generator.js, /Gruntfile.js:  Add tooltip


[comment]: 8fb75ee9e78ecb0954e1634ab85e91d533d0ab42

[2016-12-18 06:07:47] Chris Rebert made changes to /.travis.yml, /browserstack.json, /docs/assets/css/docs.css, /docs/assets/css/pack.min.css, /docs/assets/js/application.js, /docs/assets/js/blob.js, /docs/assets/js/customize.min.js, /docs/assets/js/customizer.js, /docs/assets/js/docs.min.js, /docs/assets/js/filesaver.js, /docs/assets/js/jszip.js, /docs/assets/js/raw-files.js, /docs/assets/js/uglify.js, /docs/assets/js/uglify.min.js, /docs/grunt/bs-raw-files-generator.js, /docs/_includes/old-bs-docs.html, /Gruntfile.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /package.json:  add missing semicolon


[comment]: 2a6b6f8537f3174c0a6b0baad3ef3346db12412b

[2016-12-18 06:07:49] Chris Rebert made changes to /docs/assets/js/raw-files.js, /docs/grunt/bs-raw-files-generator.js, /Gruntfile.js:  Merge pull request add copyright notice to raw-files.js


[comment]: 2d038186e3f9c2902812671b1e396f2bd37b6f47

[2016-12-18 06:07:58] Chris Rebert made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /docs/assets/js/customize.min.js, /docs/assets/js/docs.min.js, /docs/css.html, /docs/dist/css/bootstrap.css.map, /docs/dist/css/bootstrap.min.css, /docs/_includes/nav-css.html, /less/utilities.less:  add a title/description to customizer.js


[comment]: 4b5e73b842104cb2cc93fe46224b8d50587b296e

[2016-12-18 06:08:07] Chris Rebert made changes to /docs/assets/js/less.js, /docs/assets/js/less.min.js, /Gruntfile.js:  add Blob.js separate from filesaver.js Blob.js version 2013-12-27 / 0055d054acbca43eff44fc25c891055440685d9c Refs


[comment]: 04ba67d6f181dd99b7ee82f9244c8ccfd8b565e7

[2016-12-18 06:08:41] thomaswelton made changes to /README.md:  Add new varaible @icon-font-svg-id and set it to be the correct SVG font ID, used new variable in glyphicons.less


[comment]: db829f8620d7fb04b48adb5dd0ad297f0c930453

[2016-12-18 06:08:45] Chris Rebert made changes to /docs/assets/css/docs.css, /docs/customize.html, /docs/customizer-variables.jade, /docs/grunt/bs-lessdoc-parser.js, /docs/_includes/customizer-variables.html, /Gruntfile.js, /less/variables.less, /package.json:  add support for


[comment]: 9af8692307abc164e45db80e095d806fbf627bd6

[2016-12-18 06:09:27] Mark Otto made changes to /docs/components.html, /docs/examples/navbar/index.html, /docs/javascript.html:  Merge pull request add .container


[comment]: ae255447f24ef3dc995ee7939e1c8704160f0055

[2016-12-18 06:09:27] Chris Rebert made changes to /.travis.yml, /docs/about.html, /docs/components.html, /docs/css.html, /docs/getting-started.html, /docs/javascript.html, /less/forms.less, /_config.yml:  add .container follow-up to 93a4d6cc5ecdc1cbc09c4b8af2e587f4480b36cf


[comment]: 29e495f03cda05fd7fc362420ae86619c27b582e

[2016-12-18 06:10:52] Fabien made changes to /getting-started.html:  Add Embed responsive utility


[comment]: d18ba5083785052f37bc9e929fb315b144e88987

[2016-12-18 06:10:54] fat made changes to /js/dropdown.js:  add note about ios dropdown compat


[comment]: d43eb0a513abf19c4c49b9cf7e2d56db6239fafb

[2016-12-18 06:11:51] Mark Otto made changes to /.editorconfig, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/js/raw-files.js, /js/.jscs.json, /js/collapse.js, /js/modal.js, /js/popover.js, /js/tooltip.js, /package.json, /test-infra/s3_cache.py:  less fun to address


[comment]: 5eab9cbe82f90087516a7c45b2b01a58e3c037c8

[2016-12-18 06:12:03] XhmikosR made changes to /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/js/raw-files.js, /js/scrollspy.js:  Add docs-assets/css/docs.css to csslint too.


[comment]: d9266aee969b2ad57851fffd77409a997ee157d1

[2016-12-18 06:12:43] fat made changes to /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/js/raw-files.js, /js/affix.js, /js/tests/unit/affix.js:  add docs for affix events


[comment]: 50bd4edb8c2f498ac10a07250c57570489c427b0

[2016-12-18 06:12:54] fat made changes to /CONTRIBUTING.md:  fixes if affixed top add scrollTop to it position.top calculate and cache pinnedoffset independent of scrolling for initial load


[comment]: 8bc6aeb60aeacc79605549e3be12f807b0f31eb7

[2016-12-18 06:13:20] Mark Otto made changes to /about.html, /css.html, /docs-assets/css/docs.css, /_config.yml, /_includes/nav-about.html, /_includes/nav-css.html, /_layouts/default.html:  add what


[comment]: 176e35d33d1dfc5a81df58462d158e90e4cf4cd8

[2016-12-18 06:13:31] Mark Otto made changes to /_includes/glyphicons.html:  rework downloads to simplify and add sass


[comment]: c66924cc1ba7c1031818aceb8cd126a68a700bcf

[2016-12-18 06:13:33] Mark Otto made changes to /css.html:  add section for contents


[comment]: 810c7ec4f8004129b88eba4aee15475d5d6f79ba

[2016-12-18 06:13:38] Mark Otto made changes to /package.json:  Merge pull request add new variables for pagination to improve support of customizing


[comment]: 7f599cedf3a9b3302bbbd8b6442354f8cf123fb2

[2016-12-18 06:13:41] Tobias Lindig made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /less/type.less:  add new variables for pagination to improve support of customizing


[comment]: c262e5b47c4136dd1a1e7974472aaae6852bcfdc

[2016-12-18 06:14:25] Mark Otto made changes to /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.css.map, /dist/css/bootstrap.css, /dist/css/bootstrap.css.map, /Gruntfile.js:  add source maps


[comment]: 0d0b5c7ddbd60808716a4cd41f3ba6aa40707cc1

[2016-12-18 06:14:27] Mark Otto made changes to /.travis.yml, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /Gruntfile.js, /less/input-groups.less, /package.json, /sauce_browsers.yml, /test-infra/node_modules_cache.py, /test-infra/s3_cache.py, /_includes/nav-getting-started.html:  add inline note about navbar sizing


[comment]: 7f6cf5e50c687bc369edbf8604bdffcc8b165fb1

[2016-12-18 06:15:33] Zlatan Vasović made changes to /less/panels.less, /less/variables.less:  Add


[comment]: 37b2c8a812337a6ed9324ba2e5dab9afbc5ad3ce

[2016-12-18 06:15:39] Tobias Lindig made changes to /less/modals.less:  add dist files.


[comment]: fbf31f965e27a6665c7e0f2d97eb74c0df7585d4

[2016-12-18 06:16:07] Mark Otto made changes to /docs-assets/js/customize.js, /docs-assets/js/customizer.js, /less/breadcrumbs.less, /less/variables.less, /README.md:  Add new template, Cover


[comment]: bdd0890c0f076f6f3c008de2884e53d581f142d1

[2016-12-18 06:16:09] Mark Otto made changes to /.csscomb.json, /.csslintrc, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/js/application.js, /docs-assets/js/customize.js, /docs-assets/js/customizer.js, /docs-assets/js/less.js, /docs-assets/js/raw-files.js, /Gruntfile.js, /javascript.html, /less/breadcrumbs.less, /less/button-groups.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/panels.less, /less/responsive-utilities.less, /less/type.less, /less/variables.less, /package.json, /README.md, /_includes/header.html:  Merge pull request Use variables for breadcrumb padding


[comment]: 2547f1e20f94c592b4125de9006cc45b560af51e

[2016-12-18 06:16:12] Zlatan Vasović made changes to /.csscomb.json, /.csslintrc, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/js/application.js, /docs-assets/js/customize.js, /docs-assets/js/customizer.js, /docs-assets/js/less.js, /docs-assets/js/raw-files.js, /Gruntfile.js, /javascript.html, /less/button-groups.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/panels.less, /less/responsive-utilities.less, /less/type.less, /less/variables.less, /package.json, /README.md, /_includes/header.html:  Use variables for breadcrumb padding


[comment]: 6b55e93570b97af5487db4c35a0048e54f31ce38

[2016-12-18 06:16:43] Mark Otto made changes to /Gruntfile.js:  adding json


[comment]: cbfbf1b2dd16b1aa17e3feef9a4643e98a0f967e

[2016-12-18 06:16:50] XhmikosR made changes to /.gitattributes, /.gitignore, /.travis.yml, /about.html, /bower.json, /browserstack.json, /components.html, /composer.json, /CONTRIBUTING.md, /css.html, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/css/docs.css, /docs-assets/js/application.js, /docs-assets/js/customize.js, /docs-assets/js/customizer.js, /docs-assets/js/filesaver.js, /docs-assets/js/holder.js, /docs-assets/js/jszip.js, /docs-assets/js/raw-files.js, /examples/carousel/index.html, /examples/cover/cover.css, /examples/cover/index.html, /examples/dashboard/dashboard.css, /examples/dashboard/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/non-responsive/non-responsive.css, /examples/offcanvas/index.html, /examples/offcanvas/offcanvas.css, /examples/screenshots/cover.jpg, /examples/screenshots/dashboard.jpg, /examples/screenshots/jumbotron.jpg, /examples/screenshots/theme.jpg, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer-navbar/sticky-footer-navbar.css, /examples/sticky-footer/index.html, /examples/sticky-footer/sticky-footer.css, /examples/theme/index.html, /getting-started.html, /Gruntfile.js, /javascript.html, /js/.jscs.json, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tooltip.js, /js/transition.js, /less/badges.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/input-groups.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/panels.less, /less/progress-bars.less, /less/tables.less, /less/thumbnails.less, /less/type.less, /less/variables.less, /package.json, /README.md, /_config.yml, /_includes/footer.html, /_includes/header.html, /_includes/nav-components.html, /_includes/nav-css.html, /_includes/nav-getting-started.html:  Add csslint support.


[comment]: b5008ebf9ca1c9c90a6ec73ae12e55a8f155017f

[2016-12-18 06:17:14] Mark Otto made changes to /less/mixins.less:  add vertical-align back to where it


[comment]: 90cbfc76e48659ac657ab272df9d37f99ca57cd4

[2016-12-18 06:17:19] Mark Otto made changes to /about.html, /components.html, /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /docs-assets/css/docs.css, /docs-assets/js/raw-files.js, /getting-started.html, /less/buttons.less, /less/code.less, /less/list-group.less, /less/mixins.less, /less/tables.less, /less/type.less, /less/variables.less, /README.md, /_includes/footer.html, /_includes/header.html, /_includes/nav-components.html, /_includes/nav-css.html:  Add new template, Cover


[comment]: 6273604601c58284f49b38ae4e52533b9689437c

[2016-12-18 06:17:23] Mark Otto made changes to /examples/dashboard/dashboard.css, /examples/dashboard/index.html, /examples/screenshots/dashboard.jpg, /getting-started.html:  Add .container-fluid variation for full-width containers and layouts /cc


[comment]: 73bc7d9f12b24ac71eed830ac1c345e890bc27c3

[2016-12-18 06:17:24] Mark Otto made changes to /components.html, /docs-assets/css/docs.css:  Add new template, Dashboard


[comment]: a1f737b43632f4615d54ec993dc645f858e3ca8d

[2016-12-18 06:17:40] Mark Otto made changes to /less/type.less:  grunt dist after adding .text-justify


[comment]: b441632db143e5deb729b5d7109ad73b5e4e73d6

[2016-12-18 06:17:54] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/js/application.js, /docs-assets/js/customizer.js, /Gruntfile.js, /less/forms.less:  Merge pull request add JavaScript Code Style checker integration


[comment]: 45930acdf7b7d03842011b1d20779f1762e99c30

[2016-12-18 06:18:17] Mark Otto made changes to /docs-assets/js/filesaver.js, /docs-assets/js/holder.js, /docs-assets/js/jszip.js:  Fixes Also addresses


[comment]: 4031f5ee82c2a63b6ae30320aab76083c6a488b5

[2016-12-18 06:18:22] Cyrus Stoller made changes to /examples/screenshots/jumbotron.jpg, /js/dropdown.js:  Add a migration tip for .label-important to .label-danger


[comment]: 149e7efb51a4b8c9e5eb140e3fdf5fc719cde9e4

[2016-12-18 06:18:24] Cyrus Stoller made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.min.js, /docs-assets/js/raw-files.js, /less/mixins.less:  Add a migration tip for .label to .label-default


[comment]: f2dab82d307259c9029e21fc5020ada482b0df7c

[2016-12-18 13:31:43] Chris Rebert made changes to /Gruntfile.js:  add .gitattributes file to enforce Unix newlines within the repo


[comment]: 37e46ec2b8feb2132c27ed443aba0a2973eba0d9

[2016-12-18 13:32:09] Mark Otto made changes to /less/navbar.less:  add comment


[comment]: 5a0365524d8a190c718bcb4950c423c9bef75bd9

[2016-12-18 13:32:13] Mark Otto made changes to /docs-assets/js/raw-files.js:  Rework navbar padding and margins for right aligned last-child elements This slight reworking of the navbar spacing was brought about by a problem noted in extra 15px of space on the right. Here’s what’s new: a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs fonts Gemfile Gemfile.lock grunt Gruntfile.js ISSUE_TEMPLATE.md jquery.min.js js less LICENSE Makefile nuget out2.txt out.txt package.js package.json README.md slideEvent temp.sh temp.txt Those Timeout, undesirably, wiki Removed the top, and fixed bottom navbars. Meaning, it’s still there for the default navbar. This was the root cause of the extra 15px padding for navbar forms. a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs fonts Gemfile Gemfile.lock grunt Gruntfile.js ISSUE_TEMPLATE.md jquery.min.js js less LICENSE Makefile nuget out2.txt out.txt package.js package.json README.md slideEvent temp.sh temp.txt Those Timeout, undesirably, wiki As part of this, I also replaced the existing negative margin overrides for last-child elements with more contextual ones within their sub-components. Overall not too different, but should be more effective now and easier to work with now. For example of new changes, see http://jsbin.com/odeSiSo/1/.


[comment]: 8dfe93d0b95939f36476105792592d7da7bf3c6a

[2016-12-18 13:32:21] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/js/raw-files.js, /less/button-groups.less:  Add docs example to go with


[comment]: 08e41d769a5fc34b60a307721dacc34eb36f1a1c

[2016-12-18 13:32:58] Zlatan Vasović made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/type.less:  Add missing last column float


[comment]: 3d5e598e5c9bc4d0573266e9a0aa84f988683285

[2016-12-18 13:33:06] Tobias Lindig made changes to /less/button-groups.less, /less/dropdowns.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/variables.less:  add builded files from dist/


[comment]: ccd564650abd7024e81b69311c1f6bf75e1e9bab

[2016-12-18 13:33:20] Chris Rebert made changes to /css.html:  add more missing role=form-s


[comment]: bf62a6241ac6c3d0de4c76d6048b679a7473c20f

[2016-12-18 13:33:22] Rakhat Jabagin made changes to /.gitignore, /less/mixins.less:  add role form for horizontal form example


[comment]: 6ed5a844a8ca3582240ddda70d63a3d7bfea7c50

[2016-12-18 13:33:27] Chris Rebert made changes to /.travis.yml, /bower.json, /browserstack.json, /components.html, /composer.json, /CONTRIBUTING.md, /css.html, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/js/customizer.js, /docs-assets/js/raw-files.js, /examples/carousel/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/theme/index.html, /getting-started.html, /Gruntfile.js, /javascript.html, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/unit/button.js, /js/tooltip.js, /js/transition.js, /less/button-groups.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/panels.less, /less/progress-bars.less, /less/tables.less, /less/thumbnails.less, /less/variables.less, /package.json, /README.md, /_config.yml:  Merge pull request added bower_components to .gitignore


[comment]: 8f589c6cfd6954b1f358b1e6c31466d7409c1c98

[2016-12-18 13:33:31] Zlatan Vasović made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /javascript.html, /less/button-groups.less:  Add Simple grammar fix.


[comment]: ba4c5dae9b8e34e90e86ba28aa6bd5acf3351f0d

[2016-12-18 13:33:32] aentan made changes to /javascript.html:  add support for button dropdowns in justified button groups


[comment]: 446f2325a6e4f730939e0fa3e12ba1f5fc53f27f

[2016-12-18 13:33:33] Chris Rebert made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/navbar.less:  add explanatory comment Re:


[comment]: 56f6847ed60b5a8a15861a5db31676fe9901ff41

[2016-12-18 13:33:49] Cina S. made changes to /js/dropdown.js, /less/navbar.less:  Add missing data namespace for dropdown


[comment]: c1c2a8e18867bfa1644928428c693b367a5617a1

[2016-12-18 13:33:55] Chris Rebert made changes to /examples/justified-nav/index.html, /js/scrollspy.js:  Merge pull request add warning about WebKit bug to the justified nav example itself


[comment]: 934d1bcae588a278900018abb648242eb05328b3

[2016-12-18 13:33:57] Nathan Muir made changes to /js/tests/unit/button.js:  Add unit test for Merges


[comment]: 0da3901ed5a6d498af8b7c76b61d004a003f716b

[2016-12-18 13:34:01] Zlatan Vasović made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/css/docs.css, /less/type.less:  Add missing


[comment]: ceefbce100cd1a2fef057427a50fd08a401e93ad

[2016-12-18 13:34:11] Chris Rebert made changes to /about.html, /docs-assets/css/docs.css, /docs-assets/js/application.js, /examples/justified-nav/index.html, /index.html, /_includes/nav-main.html, /_includes/old-bs-docs.html, /_layouts/default.html, /_layouts/home.html:  add warning about WebKit bug to the justified nav example itself


[comment]: 18318b81b080de83567488031f13d9394ae21c16

[2016-12-18 13:34:31] Ross Allen made changes to /_includes/footer.html:  Add async attribute to Twitter widget script


[comment]: 68fc2f2515b147ed0e55831f66e30e1e769e1079

[2016-12-18 13:34:32] Ross Allen made changes to /_includes/footer.html:  Add protocol for jQuery to work when accessed as file URLs without protocols get file: prepended when their document is loaded as a file. Make sure the docs can always be opened by specifying a protocol.


[comment]: 13b96677bacf3de360a762d11ad0e0007f0710da

[2016-12-18 13:34:34] Chris Rebert made changes to /.travis.yml, /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/js/customizer.js, /getting-started.html, /less/forms.less, /less/panels.less:  Merge pull request add Grunt task to change version numbers


[comment]: 70db224073ddaa6d4e8378e265955a0d9dbd7cbc

[2016-12-18 13:34:37] Thanos Lefteris made changes to /examples/carousel/index.html, /examples/jumbotron/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/offcanvas/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/theme/index.html:  Add toogle nav for screen readers in examples


[comment]: b8f9f82d182d8300246ba9c4e75a5db6e77f62d3

[2016-12-18 13:34:49] Bas Bosman made changes to /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/thumbnails.less, /less/variables.less, /less/wells.less:  Add well-border variable Add a variable to allow the well border color to be specified. The reason I requires an explicit border color on well-like constructs. This variable allows me to easily override the default to use that color.


[comment]: f9eec5b60a1e84c6ffa1ae6bd53b9e064018d961

[2016-12-18 13:35:02] Zlatan Vasović made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/glyphicons.less:  Add -moz-osx-font-smoothing


[comment]: aff291e1ca998591b6615f6bde3e10e1dae2403b

[2016-12-18 13:35:10] Zlatan Vasović made changes to /components.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/mixins.less, /less/progress-bars.less:  Add .animation


[comment]: 20cba845c26b04799de7a7a6d9554e9fd6d21eab

[2016-12-18 13:35:20] Zlatan Vasović made changes to /components.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /Gruntfile.js, /js/tests/unit/button.js, /js/tests/unit/popover.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /less/carousel.less, /less/mixins.less, /less/navbar.less, /less/progress-bars.less, /less/type.less, /package.json:  Add another newline to improve final code readability This divides banner from code.


[comment]: a58c83a317f9fa741fe2f6df213616d5538b5c9b

[2016-12-18 13:35:24] Chris Rebert made changes to /less/type.less:  add missing space before open curly brace


[comment]: 9a2d16976285bd2f552a9c81bae719b4e7607bd0

[2016-12-18 13:35:29] Zlatan Vasović made changes to /less/badges.less, /less/labels.less:  Add quick fix to labels and badges in buttons


[comment]: c71f89518f88d05e4a2f202264498ac85242fcbd

[2016-12-18 13:35:45] Mark Otto made changes to /examples/navbar/navbar.css:  Fix up padding on default navbar example


[comment]: 15f15cafd6624724c05b31933f6ec0a096b9766e

[2016-12-18 13:36:01] Rogério Yokomizo made changes to /.gitignore:  added bower_components to .gitignore


[comment]: 77bb7502bc7112f915b32940c1fe5d8555230c30

[2016-12-18 13:36:04] LFeh made changes to /less/modals.less, /less/variables.less:  Options of sizes added in modal


[comment]: 73bb911b2958219bc537c24efda26919e8b774d7

[2016-12-18 13:36:07] Chris Rebert made changes to /docs-assets/js/ie8-responsive-file-warning.js, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /javascript.html, /_includes/header.html:  JS docs: add cross-reference to Getting Started mobile modal section


[comment]: 96a19c18fbef89a4f4ae261ae78e7fc26e9d2dd8

[2016-12-18 13:36:12] Mark Otto made changes to /about.html, /components.html, /CONTRIBUTING.md, /css.html, /docs-assets/css/docs.css, /docs-assets/js/application.js, /docs-assets/js/customizer.js, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /getting-started.html, /less/breadcrumbs.less, /less/code.less, /LICENSE-MIT, /README.md, /_includes/header.html:  copy change, add to buttons anchor section


[comment]: 4d663e38798451a2055bfc14c9b74e71563918a1

[2016-12-18 13:36:19] Chris Rebert made changes to /CONTRIBUTING.md:  add note about third-party JS, CDNs, and HTTPS


[comment]: e317e116fda3b43a79cca672e120f5930a612ee1

[2016-12-18 13:36:30] Chris Rebert made changes to /getting-started.html:  add dots to class name references for consistency


[comment]: dd5c8a53eec70ea84bc89235e2a4cd0439034219

[2016-12-18 13:36:32] Rhodry Korb made changes to /CONTRIBUTING.md, /customize.html, /docs-assets/js/raw-files.js, /less/breadcrumbs.less, /less/modals.less, /less/variables.less, /LICENSE-MIT, /README.md:  Add Note About Changing to MIT


[comment]: a44bd01628d66b92bee3eaef7e4b4f21b5525de6

[2016-12-18 13:36:38] Mark Otto made changes to /examples/signin/index.html:  Merge pull request adding required attribute for example signin form


[comment]: 4e1808930a7ad9cbfcf76a5b05ac90bced761eb8

[2016-12-18 13:36:40] Chris Rebert made changes to /getting-started.html, /javascript.html:  add IDs to frequently-referenced parts of the docs


[comment]: ee8ba8b54039b7192fbb2da862d152189a5bb766

[2016-12-18 13:36:52] wangsai made changes to /about.html, /getting-started.html:  Add description. And complete russian and spanish languages


[comment]: 25607c268337c6505f633309e2765cf328a6896b

[2016-12-18 13:37:08] Mark Otto made changes to /.gitignore, /about.html, /assets/css/docs.css, /assets/css/pygments-manni.css, /assets/ico/apple-touch-icon-114-precomposed.png, /assets/ico/apple-touch-icon-144-precomposed.png, /assets/ico/apple-touch-icon-57-precomposed.png, /assets/ico/apple-touch-icon-72-precomposed.png, /assets/ico/favicon.png, /assets/js/application.js, /assets/js/customizer.js, /assets/js/filesaver.js, /assets/js/holder.js, /assets/js/html5shiv.js, /assets/js/jquery.js, /assets/js/jszip.js, /assets/js/less.js, /assets/js/raw-files.js, /assets/js/respond.min.js, /assets/js/uglify.js, /components.html, /CONTRIBUTING.md, /css.html, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/fonts/glyphicons-halflings-regular.eot, /dist/fonts/glyphicons-halflings-regular.svg, /dist/fonts/glyphicons-halflings-regular.ttf, /dist/fonts/glyphicons-halflings-regular.woff, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs-assets/css/docs.css, /docs-assets/css/pygments-manni.css, /docs-assets/ico/apple-touch-icon-144-precomposed.png, /docs-assets/ico/favicon.png, /docs-assets/js/application.js, /docs-assets/js/customizer.js, /docs-assets/js/filesaver.js, /docs-assets/js/holder.js, /docs-assets/js/jszip.js, /docs-assets/js/less.js, /docs-assets/js/raw-files.js, /docs-assets/js/uglify.js, /DOCS-LICENSE, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /fonts/glyphicons-halflings-regular.eot, /fonts/glyphicons-halflings-regular.svg, /fonts/glyphicons-halflings-regular.ttf, /fonts/glyphicons-halflings-regular.woff, /getting-started.html, /Gruntfile.js, /javascript.html, /js/.jshintrc, /js/tests/index.html, /less/alerts.less, /less/bootstrap.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/panels.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/theme.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /package.json, /README.md, /_config.yml, /_includes/footer.html, /_includes/header.html, /_includes/nav-about.html, /_includes/nav-css.html, /_includes/nav-getting-started.html, /_includes/nav-main.html, /_layouts/default.html, /_layouts/home.html:  add translations, copy edit a few things, and fix alignment of ads


[comment]: ed12d41caed288b47f1f225115503d3086d69e6a

[2016-12-18 13:37:30] Mark Otto made changes to /css.html:  add docs example for


[comment]: 6a93e729db1f7096cbebf3216968fd2b9b9ec738

[2016-12-18 13:37:40] Mark Otto made changes to /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/css/docs.css, /examples/carousel/index.html, /less/grid.less, /less/mixins.less, /_includes/header.html:  Merge pull request address


[comment]: 6c9ec3d87f400d77dbb598bff22b0e98a517e29c

[2016-12-18 13:37:46] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css:  run grunt dist on .small additions


[comment]: 8098f4e5ba36814030304867092aa268aaf370f1

[2016-12-18 13:37:52] Zlatan Vasović made changes to /CONTRIBUTING.md, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs-assets/css/docs.css, /docs-assets/js/application.js, /docs-assets/js/customizer.js, /docs-assets/js/holder.js, /docs-assets/js/html5shiv.js, /docs-assets/js/jquery.js, /docs-assets/js/raw-files.js, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /getting-started.html, /Gruntfile.js, /javascript.html, /js/tests/index.html, /less/grid.less, /less/mixins.less, /less/type.less, /package.json, /README.md, /_includes/footer.html, /_includes/header.html:  Add more functionality to .small


[comment]: c42af6951f0a665f9ad1d35a3a74051adb0aae03

[2016-12-18 13:38:08] Chris Rebert made changes to /examples/carousel/index.html:  address


[comment]: a97918297e0fe8253b4ad9f8a63a1186eae979c4

[2016-12-18 13:38:54] Chris Rebert made changes to /components.html, /css.html, /customize.html, /getting-started.html, /Gruntfile.js, /javascript.html, /package.json, /README.md:  add maintenance note regarding


[comment]: 1c1850f63eac532b6a1fb89e6b5ea28b2c8168ec

[2016-12-18 13:39:27] Travesty3 made changes to /js/collapse.js:  Add


[comment]: 735105ae7274f5c6175d0b2550fc35597e09bee4

[2016-12-18 13:39:30] Julian Thilo made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/fonts/glyphicons-halflings-regular.eot, /dist/fonts/glyphicons-halflings-regular.svg, /dist/fonts/glyphicons-halflings-regular.ttf, /dist/fonts/glyphicons-halflings-regular.woff, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /fonts/glyphicons-halflings-regular.eot, /fonts/glyphicons-halflings-regular.svg, /fonts/glyphicons-halflings-regular.ttf, /fonts/glyphicons-halflings-regular.woff, /getting-started.html, /less/glyphicons.less, /_includes/header.html:  Add note about IE mode tag being included in docs


[comment]: cde1b9a1782a6592e2d41ce2ad60aadd74e5539c

[2016-12-18 13:40:26] Kevin Lisota made changes to /javascript.html, /less/mixins.less, /less/thumbnails.less:  add responsive CSS to hyperlinked images when thumbnail caption markup is used When thumbnail caption markup is used in combination with a hyperlinked image, the image is not responsive.


[comment]: 2381ab088bda18b4fa3fa041cc3f42ae4c959502

[2016-12-18 13:40:37] Jake Buob made changes to /less/navs.less, /less/variables.less:  Add nav-pills-border-radius variable


[comment]: 851acf3f33b8e8b3fe0440f4908f218ed3ad2c82

[2016-12-18 13:40:47] Chris Rebert made changes to /components.html:  add same accessibility warning from .form-inline to .navbar-form docs


[comment]: 291a23aa4fc62e7593d4471af2b438aa1017a86a

[2016-12-18 13:40:48] Mark Otto made changes to /assets/css/docs.css, /assets/js/raw-files.js, /customize.html, /less/variables.less:  Massive customizer audit and overhaul I probably missed a few things and screwed up a few others, but this takes the place of much of should be reserved for v3.1—but I have rejiggered the layout, added missing ones, corrected wrong values, etc. /cc @cvrebert @juthilo @saas786


[comment]: 306d850d3a710fd2124b05b8ff23b7f498f3eaae

[2016-12-18 13:40:50] Chris Rebert made changes to /getting-started.html, /javascript.html:  add modal


[comment]: 84567af1a8f49fc70d6cd83630c59cdbefca5b13

[2016-12-18 13:41:13] Mark Otto made changes to /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /Gruntfile.js, /less/bootstrap.less, /less/type.less, /package.json:  Merge pull request Remove display: block from address


[comment]: 3d97454c09acf9636ff315f4ea601aa1fb340f1c

[2016-12-18 13:41:24] Topsitemakers made changes to /assets/css/docs.css, /examples/signin/index.html, /getting-started.html, /README.md, /_includes/nav-getting-started.html:  adding required attribute for example signin form


[comment]: 77549410d52f86c2d42136014f5a2ae21f4cabee

[2016-12-18 13:41:31] Mark Otto made changes to /-f, /==, /A, /a.out, /Add, /and, /assets/css/docs.css, /be, /bit, /bower.json, /callouts, /callouts,, /CHANGELOG.md, /CNAME, /colored, /command_file1.sh, /community, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /dist, /docs, /Fixes, /fonts, /Gemfile, /Gemfile.lock, /getting-started.html, /grunt, /Gruntfile.js, /headings, /history,, /img, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /LICENSE, /lighterweight, /Makefile, /new, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /readme, /README.md, /Redesigns, /section, /slideEvent, /src, /subsections, /team,, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /typo, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /unrelated, /Welcome, /wiki, /with, /_config.yml, /_includes/nav-getting-started.html:  Add Welcome section to docs == a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs


[comment]: 124c80b30a3dccbc5718873d546b0912b91795a1

[2016-12-18 13:41:56] Mark Otto made changes to /css.html:  add docs callout to mention


[comment]: fbd7f2e052280f1e4ccdf7654be2e97c43ef4594

[2016-12-18 13:41:58] Cameron Cundiff made changes to /components.html:  Add visibly hidden button text for screen reader users. [Finishes


[comment]: e4514b4596a0fe9d904724c5d807c9cbd2e3771e

[2016-12-18 13:42:15] Mark Otto made changes to /getting-started.html, /javascript.html:  Merge pull request address


[comment]: 01361951e695d4313131ba85c9517cbc50000439

[2016-12-18 13:42:16] Chris Rebert made changes to /getting-started.html, /javascript.html:  address


[comment]: a245c0d1cd6d82b5e1cdedd5039ba572e3b4373b

[2016-12-18 13:42:33] Mark Otto made changes to /js/affix.js, /less/type.less:  derp, add on to


[comment]: 95c796d61e40e7c12aef75ba8dff4bf211ccbb8f

[2016-12-18 13:43:11] Julian Thilo made changes to /-f, /==, /A, /a.out, /bower.json, /callout, /CHANGELOG.md, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Converted, /Creators, /decrement, /dist, /docs, /fonts, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /in, /ISSUE_TEMPLATE.md, /javascript.html, /jquery.min.js, /js, /less, /less/grid.less, /LICENSE, /Makefile, /note, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /popover, /Re-added, /README.md, /same, /section, /slideEvent, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /wiki, /_config.yml:  Fix == a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs


[comment]: f5676467386be32a957e3a4753c852b4b541d00a

[2016-12-18 13:43:21] jhr007 made changes to /getting-started.html:  Add a change to the progress bar. In v3 the inner progress bar should have .progress-bar not .bar


[comment]: 4f28fdd22787c2ff96d69d037760db0b7b40648d

[2016-12-18 13:43:35] Mark Otto made changes to /-f, /==, /a.out, /absolute, /and, /around, /between, /bower.json, /CHANGELOG.md, /CNAME, /command_file1.sh, /composer.json, /container, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /display, /dist, /docs, /document, /examples/carousel/carousel.css, /Flip, /flow, /fonts, /for, /from, /fu, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /in, /instead, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /LICENSE, /Makefile, /margin, /more, /navbar, /negative, /no, /nuget, /of, /out.txt, /out2.txt, /package.js, /package.json, /padding, /positioning, /proper, /README.md, /remove, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /Use, /viewports, /wiki, /xs, /_config.yml:  Fixes == a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs


[comment]: 26728576f3ed385d292858a61b0458a9cf4b39aa

[2016-12-18 13:44:16] XhmikosR made changes to /package.json:  Add bugs property to package.json.


[comment]: 77bee02c85073572accdbceb94cb2055744f0467

[2016-12-18 13:44:18] Tom Pietschker made changes to /components.html:  add role=button


[comment]: c02f98a7bf99d3326b122111ff65591c11021762

[2016-12-18 13:44:19] Minku Lee made changes to /customize.html:  Add missing period on customize page.


[comment]: 7796e645c98fe527261d85ad2fec01720e3fe455

[2016-12-18 13:44:21] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/thumbnails.less:  Add margin to thumbnails for proper spacing Hadn think to have margin on the bottom of thumbnails for spacing when stacking


[comment]: d977c9902d346862879f6b1c5cc4f8385ed27645

[2016-12-18 13:44:38] Chris Rebert made changes to /examples/offcanvas/offcanvas.css:  Merge pull request javascript.html: add data-ride note


[comment]: 92bb465ba3a33dd53f61e01aad97abf10e4f7166

[2016-12-18 13:44:38] Ben Combee made changes to /examples/offcanvas/offcanvas.css, /javascript.html:  javascript.html: add data-ride note carousel docs were missing mention of the data-ride attribute used to automatically start the carousel at load time


[comment]: 34db0028757736d924eac6a1b0a25a55b3fbcfcf

[2016-12-18 13:45:12] Chris Rebert made changes to /javascript.html:  Merge pull request docs: add explanation for adding tooltips to disabled elements


[comment]: 5d39794287c2a28d9d77ce3ac2b2c0fba0c24dfd

[2016-12-18 13:45:15] bcarrell made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /javascript.html, /less/tables.less:  docs: add explanation for adding tooltips to disabled elements, closes


[comment]: c52e1b85ab5ae00ba8c33d8db3c2850ea0065f66

[2016-12-18 13:45:17] Felix Hirschfeld made changes to /less/mixins.less, /less/tables.less:  Add mixin for transition-property It


[comment]: 3318a982290817b40b21a6405b85f791180b5129

[2016-12-18 13:45:20] Mark Otto made changes to /css.html, /getting-started.html, /javascript.html, /package.json, /README.md, /_layouts/home.html:  add blog link to homepage


[comment]: 24f57bdf41b81fd898db0fc2b946ffd1e7b843ee

[2016-12-18 13:45:21] Mark Otto made changes to /README.md:  Merge pull request add David


[comment]: 615ca89b1bc6c5058dab6687776bdbe096c3fd8e

[2016-12-18 13:45:21] Mark Otto made changes to /css.html:  Merge pull request add cross-reference to .navbar-left/right in .pull-left/right docs


[comment]: 354e2ee4f90d8a561ac7c04f35249ca30fdd1e50

[2016-12-18 13:45:23] Chris Rebert made changes to /css.html, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tooltip.js, /js/transition.js:  add cross-reference to .navbar-left/right in .pull-left/right docs


[comment]: c5cfc690ddeb83eccd1fdafd115a3be6e4cc0897

[2016-12-18 13:45:26] Barry vd. Heuvel made changes to /less/glyphicons.less, /less/mixins.less:  Add missing methods Added missing mixins: rotateX rotateY perspective perspective-origin transform-origin


[comment]: 31641d3d6d4c7584b9b4d0ecd1de178c18a75b6f

[2016-12-18 13:45:30] Chris Rebert made changes to /README.md:  add David


[comment]: bbc32f7e7993cd36190e458b47fc333174a9992e

[2016-12-18 13:45:44] Chris Rebert made changes to /customize.html:  add header font size vars to customizer page


[comment]: a9d1f901c5006bd1cae8ab9eecd7491250067e87

[2016-12-18 13:45:51] Rouven Weßling made changes to /components.html, /less/responsive-utilities.less:  Add role=toolbar to elements with .btn-toolbar.


[comment]: c64a8cfc72c2c6ef1b766aeb019b22dc75f6d6bd

[0000-00-00 00:00:00] fat made changes to /assets/js/customizer.js, /customize.html, /Gruntfile.js, /validation-status.json:  add glyphicons to customizer


[comment]: 7bc845abfa7aed4c1647ff537bd8bca80df20da3

[2016-12-18 13:46:04] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/navbar.less, /less/tables.less, /less/variables.less:  Add default navbar z-index to fix iOS doesn specify one for the parent navbar.


[comment]: 8b24c47788d71565047125470a5cb7acf1f5f591

[2016-12-18 13:46:20] al // @idest made changes to /assets/css/docs.css, /components.html, /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/carousel/carousel.css, /less/labels.less, /less/navbar.less, /_includes/nav-components.html:  Add background-color to carousel. Set a background color for the carousel example so that white text is now legible. Also fixed typo on line 97.


[comment]: 7481aa73984fd51e6447a2928e339fd8c2e9abc6

[2016-12-18 13:46:23] Mark Otto made changes to /_includes/nav-components.html:  Add subnav link for panels with tables


[comment]: d8128fca945c7a9e6aab3302e8ea0b9badb9b73f

[2016-12-18 13:46:26] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/labels.less:  Change up label padding to equalize top and bottom


[comment]: 5639287d5d06ca79aeaf71a31fdaf8c0db6b0188

[2016-12-18 13:46:30] Mark Otto made changes to /css.html, /_includes/nav-css.html:  Copy edits, fix classes for demo, add subnav links


[comment]: 7818c5e1868de501e2686ed1ff734c6f337bba79

[2016-12-18 13:46:33] Elvis Ratzlaff made changes to /assets/css/docs.css, /assets/js/customizer.js, /components.html, /css.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/jumbotron-narrow/jumbotron-narrow.css, /examples/justified-nav/justified-nav.css, /getting-started.html, /Gruntfile.js, /index.html, /javascript.html, /less/glyphicons.less, /less/grid.less, /less/responsive-utilities.less, /less/tables.less, /less/type.less, /_config.yml, /_includes/nav-css.html, /_includes/nav-getting-started.html, /_includes/nav-main.html, /_layouts/default.html, /_layouts/home.html:  Add Test case to documentation


[comment]: e989acfc7966b78c09bc9bbdb4e9284b983074b4

[2016-12-18 13:47:03] Mark Otto made changes to /assets/css/docs.css, /components.html, /css.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/jumbotron-narrow/jumbotron-narrow.css, /examples/justified-nav/justified-nav.css, /getting-started.html, /index.html, /javascript.html, /less/glyphicons.less, /less/grid.less, /less/tables.less, /_config.yml, /_includes/nav-css.html, /_includes/nav-main.html, /_layouts/default.html, /_layouts/home.html:  Add responsive tables with help of


[comment]: ed3e870da827cb7031b333a2c62212ad6912d670

[2016-12-18 13:47:28] Chris Rebert made changes to /getting-started.html:  tweak formatting of additional migration notes


[comment]: 2ca46ff97e8a5eab7f652cd2e318bc201012b4ab

[2016-12-18 13:47:29] Chris Rebert made changes to /getting-started.html:  add angle brackets


[comment]: ef68cf8ebdabccfa4bb9126acdc79f0510b04537

[2016-12-18 13:47:37] Julian Thilo made changes to /components.html, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/sticky-footer-navbar/index.html, /examples/theme/index.html, /Gruntfile.js, /javascript.html, /less/button-groups.less, /less/forms.less, /less/navbar.less, /less/scaffolding.less, /less/theme.less, /less/variables.less, /_layouts/home.html:  Add new navbar-default class to examples


[comment]: 0c9bf6bcce0e30688b78805fd539861cb081414f

[2016-12-18 13:48:19] Mark Otto made changes to /examples/justified-nav/justified-nav.css:  remove padding from justified nav masthead and footer


[comment]: 09d80fab999c103dccbf56fc75f02d62a08a2fe4

[2016-12-18 13:48:39] Mark Otto made changes to /assets/css/docs.css, /css.html, /customize.html, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron-narrow/jumbotron-narrow.css, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/justified-nav/justified-nav.css, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /getting-started.html, /index.html, /less/grid.less, /_config.yml, /_includes/nav-main.html, /_layouts/default.html, /_layouts/home.html:  Merge pull request add IE


[comment]: 0c094efe28b34d9eba5a5690ec83c49de423ae1e

[2016-12-18 13:48:44] saiwang made changes to /assets/css/docs.css, /css.html, /customize.html, /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron-narrow/jumbotron-narrow.css, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/justified-nav/justified-nav.css, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/non-responsive/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html, /examples/theme/index.html, /getting-started.html, /index.html, /less/grid.less, /_config.yml, /_includes/nav-main.html, /_layouts/default.html, /_layouts/home.html:  add IE


[comment]: 6b74b871df0103d9afc089a2c0391c050d2666da

[2016-12-18 13:48:48] Mark Otto made changes to /assets/css/docs.css:  clean up padding and alignment and stuff


[comment]: 95732b429fc9b71f14c544586885a449bd5efddc

[2016-12-18 13:48:51] fat made changes to /assets/js/customizer.js, /customize.html:  add dependency support to customizer


[comment]: 811120ffa2044825090ed3d0937fca1cddc7777c

[2016-12-18 13:48:52] Mark Otto made changes to /customize.html:  Add data-dependency to less and js files in customizer


[comment]: 5539db523743c177a2ebb7d878343776abf6b7b4

[2016-12-18 13:48:55] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/navbar/index.html, /less/jumbotron.less, /less/navbar.less:  Navbar update Addresses a few different cases where the navbar has and doesn container, and accordingly adjusts the padding and margin of key elements.


[comment]: d713f8341c26b1705a94fd890a92695d271dfb5b

[0000-00-00 00:00:00] Mark Otto made changes to /-f, /1573, /2931, /3549, /887, /==, /A, /a.out, /Alignment, /and, /assets/js/customizer.js, /bower.json, /CHANGELOG.md, /CNAME, /command_file1.sh, /components.html, /composer.json, /container,, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /corners, /Creators, /customize.html, /decrement, /default, /Defaults, /display, /dist, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /docs, /example, /examples/jumbotron-narrow/index.html, /examples/jumbotron-narrow/jumbotron-narrow.css, /examples/jumbotron/index.html, /examples/jumbotron/jumbotron.css, /examples/screenshots/jumbotron.jpg, /extra, /Fixes, /fonts, /full, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /has, /have, /img, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /js/tooltip.js, /js/transition.js, /jumbotron, /less, /less/jumbotron.less, /LICENSE, /Makefile, /no, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /rounded, /show, /slideEvent, /src, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /to, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /Updates, /viewport, /When, /width, /wiki, /will, /_config.yml:  Update jumbotron == 1573 2931 3549 887 Alignment a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs


[comment]: 734b6acf132d339995462b8949ab1d2fc9524cd1

[2016-12-18 13:49:09] fat made changes to /assets/js/customizer.js, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /examples/screenshots/theme.jpg, /examples/theme/index.html, /examples/theme/theme.css, /getting-started.html, /Gruntfile.js, /js/tooltip.js, /js/transition.js, /less/bootstrap.less, /less/theme.less:  add small fix for tooltip consistency + fix customizer syntax issue


[comment]: 00d2986858832c3759778adfa31757f846a46b59

[2016-12-18 13:49:15] fat made changes to /assets/js/customizer.js, /assets/js/jquery.bbq.min.js, /customize.html, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/screenshots/theme.jpg, /examples/signin/index.html, /examples/theme/index.html, /examples/theme/theme.css, /getting-started.html, /Gruntfile.js, /less/bootstrap.less, /less/theme.less, /_includes/footer.html:  add logging


[comment]: c56a749323836b7e0b7401d41de1d0c68a7cb7a8

[2016-12-18 13:49:24] Mark Otto made changes to /-f, /1573, /2931, /3549, /887, /==, /a.out, /additional, /Adds, /Alignment, /all, /and, /assets/js/customizer.js, /assets/js/jquery.bbq.min.js, /bootstrap-theme.css, /bootstrap-theme.min.css, /bower.json, /CHANGELOG.md, /CNAME, /command_file1.sh, /compiles,, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /customize.html, /decrement, /dist, /dist/css/bootstrap-theme.css, /dist/css/bootstrap-theme.min.css, /docs, /example, /examples/screenshots/theme.jpg, /examples/theme/index.html, /examples/theme/theme.css, /file, /files, /fonts, /for, /Gemfile, /Gemfile.lock, /getting-started.html, /grunt, /Grunt,, /Gruntfile.js, /img, /ISSUE_TEMPLATE.md, /javascript.html, /jquery.min.js, /js, /less, /less/bootstrap.less, /less/theme.less, /LICENSE, /Makefile, /new, /nuget, /out.txt, /out2.txt, /overrides, /package.js, /package.json, /provide, /README.md, /slideEvent, /src, /styles, /temp.sh, /temp.txt, /the, /theme, /theme.less, /Those, /Timeout,, /to, /two, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /via, /wiki, /_config.yml, /_includes/footer.html:  Finish first pass at and docment Bootstrap v2-ish theme == 1573 2931 3549 887 Alignment a.out bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs


[comment]: e58721995879da2e866f27d389dfa9ed9da4d0b5

[2016-12-18 13:49:38] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/navbar.less:  Fix navbar brand alignment by removing header padding when above 768px


[comment]: 90d5e48f5f2d9d9619eb819fc914804064a3adaa

[2016-12-18 13:49:39] Mark Otto made changes to /assets/css/docs.css, /customize.html:  Add alert for customizer errors


[comment]: 5d84e02c1caf6c670dea2a877b4a375615871341

[2016-12-18 13:49:40] fat made changes to /customize.html, /Gruntfile.js:  add the customizer builder to the default grunt task


[comment]: d754e6564d8fd8fe1447ba6674eb9e041a6190b2

[2016-12-18 13:49:46] fat made changes to /javascript.html, /js/dropdown.js:  add some crap


[comment]: 1d53dd31f5a6c9be04177e251756909847e6fc0a

[2016-12-18 13:49:49] fat made changes to /components.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /examples/non-responsive/index.html, /examples/non-responsive/non-responsive.css, /examples/screenshots/carousel.jpg, /examples/screenshots/grid.jpg, /examples/screenshots/jumbotron-narrow.jpg, /examples/screenshots/jumbotron.jpg, /examples/screenshots/justified-nav.jpg, /examples/screenshots/navbar-fixed.jpg, /examples/screenshots/navbar-static.jpg, /examples/screenshots/navbar.jpg, /examples/screenshots/non-responsive.jpg, /examples/screenshots/offcanvas.jpg, /examples/screenshots/sign-in.jpg, /examples/screenshots/starter-template.jpg, /examples/screenshots/sticky-footer-navbar.jpg, /examples/screenshots/sticky-footer.jpg, /getting-started.html, /javascript.html, /js/dropdown.js, /less/grid.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/panels.less, /less/responsive-utilities.less, /less/variables.less, /README.md:  add role=menu to html


[comment]: 6c765ac8211536e9701e996416b8a5296590d5fd

[0000-00-00 00:00:00] Mark Otto made changes to /examples/non-responsive/index.html, /examples/non-responsive/non-responsive.css, /examples/screenshots/non-responsive.jpg, /getting-started.html:  add nonresponsive template to examples


[comment]: 484d51ce4897e81c018786b4ecc1825d4c67ee3c

[2016-12-18 13:50:03] fat made changes to /components.html, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /javascript.html, /js/modal.js, /js/tests/unit/modal.js:  add doc comment for


[comment]: 53c80ed9cbeff8a3c58abe0f824ff68ef56d617a

[2016-12-18 13:50:16] fat made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /getting-started.html, /javascript.html, /less/dropdowns.less, /less/panels.less:  add comment addressing


[comment]: 3505606d346488e3761dbe9c421b32547bcb9b0c

[2016-12-18 13:50:21] Mark Otto made changes to /examples/carousel/index.html, /examples/grid/index.html, /examples/jumbotron-narrow/index.html, /examples/jumbotron/index.html, /examples/justified-nav/index.html, /examples/navbar-fixed-top/index.html, /examples/navbar-static-top/index.html, /examples/navbar/index.html, /examples/offcanvas/index.html, /examples/signin/index.html, /examples/starter-template/index.html, /examples/sticky-footer-navbar/index.html, /examples/sticky-footer/index.html:  add respond.js to all examples


[comment]: e4bb388bc91790d2b0a0ff0be1f329945adcc3ff

[2016-12-18 13:50:25] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/mixins.less, /less/scaffolding.less:  Make negative margins on rows the default, not just in containers, and add padding to body to compensate


[comment]: 07d15c49270ded26324d3bfd7e20ce815a247aac

[2016-12-18 13:50:26] Chris Rebert made changes to /examples/carousel/index.html:  carousel example: add alt text to images


[comment]: de39c2f896a51d19e4402815cf3ec250d7f13252

[2016-12-18 13:50:27] Chris Rebert made changes to /examples/carousel/index.html:  carousel example: add dummy


[comment]: 7cd35f0cb6d17d6117264f71f175a9e5b0b09580

[2016-12-18 13:51:33] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/buttons.less, /less/mixins.less:  nuke bg image on active/open for buttons for when we add gradients


[comment]: 2690a3dc3185e9666384cf6982354f0456473da7

[2016-12-18 13:51:51] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/forms.less:  Add to


[comment]: 49e95f2bcfd71e12b0c3d45c6019482288cbebd9

[2016-12-18 13:51:53] Mark Otto made changes to /css.html:  add clearfix mention to another grid example and clear up examples


[comment]: 039966a0fcb4a264a6461b2248d5a0109867f1ae

[2016-12-18 13:52:08] Mark Otto made changes to /components.html:  add call out to fix


[comment]: fb6bd757df2a066d0effab5a1eafca05ffe8e50e

[2016-12-18 13:52:27] Gabriele Cirulli made changes to /css.html, /less/mixins.less, /less/tables.less:  add information on how to disable mobile zoom to the docs


[comment]: 80ff4bf870716dd140592813b4c854781d32c22f

[2016-12-18 13:52:30] Luis Aleman made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /javascript.html, /less/navbar.less:  Add .navbar-header, and correct .nav-collapse


[comment]: 1b3896fabfb2adef82d801132ef0c834c566fa0c

[2016-12-18 13:52:34] Luis Aleman made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/navbar.less, /_layouts/default.html:  Remove .navbar-collapse padding when not in mobile context


[comment]: 3c772b1cebfed73570247691917b40fcf3d95aa2

[2016-12-18 13:53:05] Mark Otto made changes to /.gitignore, /.travis.yml, /assets/css/docs.css, /bower.json, /components.html, /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /getting-started.html, /Gruntfile.js, /javascript.html, /js/collapse.js, /less/accordion.less, /less/bootstrap.less, /less/button-groups.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/pagination.less, /less/panels.less, /less/variables.less, /package.json, /_config.yml, /_includes/nav-components.html, /_includes/nav-main.html:  lighter default navbar, add borders to navbars, tweak padding and alignments


[comment]: 8aecfb4e3f7661b8df9145e6b20f9b555fbf8cd0

[2016-12-18 13:53:40] Mark Otto made changes to /.gitignore, /.travis.yml, /components.html, /css.html, /Gruntfile.js, /javascript.html, /package.json:  Merge pull request add HTML5 validation of docs pages to the build


[comment]: f111c3e763b4a3e10efe0da4e41cd5b4847a2b74

[2016-12-18 13:53:57] Chris Rebert made changes to /components.html:  Components docs: Dropdowns section: add .sr-only toggle buttons so aria-labelledby validates


[comment]: df7c9a6d96cd5ff9ab4ad9282cd12206c0cfa5bb

[2016-12-18 13:53:58] Chris Rebert made changes to /javascript.html:  add alt text to in javascript.html


[comment]: f2cea2dc476806b164687da331128dd5cc5132fb

[2016-12-18 13:53:59] Chris Rebert made changes to /components.html:  add alt text to in components.html


[comment]: b33989a97791560f064e723cfff2ec5b4ac65eba

[2016-12-18 13:53:59] Chris Rebert made changes to /components.html, /css.html, /javascript.html:  add src attribute to holder.js-powered so that they validate use


[comment]: 3ec793072072773c2d834d99d7e4307629c18058

[0000-00-00 00:00:00] Chris Rebert made changes to /components.html:  add ARIA roles to Dropdown examples in Components docs


[comment]: bb5be0a2f9b9ed789e79603c106e8d2c7cf62305

[2016-12-18 13:54:01] Chris Rebert made changes to /.gitignore, /.travis.yml, /Gruntfile.js, /package.json:  add HTML5 validation of docs pages to the build


[comment]: 520bc8cf37c0b5424427d22ecc3190b6abf461d7

[2016-12-18 13:54:05] Chris Rebert made changes to /css.html:  add alt text to in Images section of CSS docs


[comment]: 598f811fa0838ba6153e07862621f13e6c877ca4

[2016-12-18 13:54:05] Chris Rebert made changes to /components.html:  add alt text to media object


[comment]: 5b9717ef67e679d3ae2a70023d042136db00ce71

[2016-12-18 13:54:06] Chris Rebert made changes to /components.html:  add alt text to thumbnail


[comment]: df59ecc9c40534e34a140cb5a00607c50b2b500c

[2016-12-18 13:54:06] Chris Rebert made changes to /javascript.html:  add alt text to carousel


[comment]: f5b14997766de3a7481936e669fba03e2a10241d

[2016-12-18 13:54:35] Chris Rebert made changes to /css.html:  copyedit media queries docs added in aefed0ada9791338be11dd5318b24f17f517d51a


[comment]: 8dd45053ce70227f9a18531f7a110cc05c41c15e

[2016-12-18 13:54:44] Bas Bosman made changes to /components.html, /css.html, /javascript.html:  Add missing aria-hidden attribs to close buttons


[comment]: efe62a7ef4b52229403253f8d7fd39d2d96ac875

[2016-12-18 13:54:52] Mark Otto made changes to /css.html, /less/mixins.less:  rename and refactor a smidge to add medium grid mixins


[comment]: 95affa32e6b756e54cc86b85a352aaa02e65bf9d

[2016-12-18 13:55:37] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/list-group.less:  simplify padding in list groups and margins on badges within


[comment]: ac746559980ab702b4feed6c29e22138b7b15937

[2016-12-18 13:55:38] Mark Otto made changes to /customize.html:  add another var


[comment]: 0819cfc4503ffc2084f9358b9c896b50c0ddf864

[2016-12-18 13:55:44] Mark Otto made changes to /assets/css/docs.css, /assets/js/customizer.js, /assets/js/jquery.bbq.min.js, /components.html, /css.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/input-groups.less, /less/labels.less, /less/navbar.less, /less/panels.less, /less/responsive-utilities.less, /less/thumbnails.less, /less/variables.less, /_includes/footer.html, /_includes/nav-main.html, /_layouts/customize.html, /_layouts/home.html:  addressing


[comment]: c2cfd3153bd181ebd05b347d04b3fff08fa1d890

[2016-12-18 13:56:12] Mark Otto made changes to /less/navbar.less, /less/variables.less:  addressing


[comment]: e9650f51bf9e335076ae2890915a99fee82ed9a7

[2016-12-18 13:56:13] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/labels.less:  addressing


[comment]: a66cdb0c304b701c299bdbf24a53dd6105d4429d

[2016-12-18 13:56:13] Mark Otto made changes to /less/input-groups.less, /less/variables.less:  addressing


[comment]: 83f1a75e7a8ae4570641f1fcf88c2062373fff62

[2016-12-18 13:56:14] Mark Otto made changes to /less/code.less, /less/dropdowns.less, /less/forms.less, /less/responsive-utilities.less, /less/variables.less, /_includes/nav-main.html:  addressing


[comment]: 58b90dae1570eca6c921933742bf418ebf3ee47b

[2016-12-18 13:56:16] Mark Otto made changes to /less/code.less, /less/dropdowns.less, /less/responsive-utilities.less, /less/variables.less, /_includes/nav-main.html:  addressing


[comment]: 8b76e0d0f0c5679f12935c4a3dad98917636702b

[2016-12-18 13:56:18] Mark Otto made changes to /less/code.less, /less/responsive-utilities.less, /less/variables.less:  addressing


[comment]: 5c6b995971a7795a1a95db2243d6fe2c006b1098

[2016-12-18 13:56:32] Jacob Thornton made changes to /javascript.html:  add event prefixes


[comment]: dec00eeeafaa1272b8fc3754b8d134e8d358a6ed

[2016-12-18 13:57:19] Jacob Thornton made changes to /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /js/collapse.js, /js/tests/unit/collapse.js, /js/tooltip.js, /less/popovers.less:  add loading class for mdo to style on customizer


[comment]: 3f3dfc54e77036e726154e21d1a34f1f5918b4d7

[2016-12-18 13:57:54] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/carousel.less, /less/dropdowns.less:  update use of mixins and add bg-colors where necessary


[comment]: f3bf32ffc51c1bafd60f5704a638fc56cf464386

[2016-12-18 13:58:01] Mark Otto made changes to /getting-started.html, /_includes/nav-getting-started.html:  add third party support section to the docs


[comment]: f816a18f7980d22de07f6e341551af68c3ba7958

[2016-12-18 13:58:07] Braden Whitten made changes to /js/popover.js, /README.md:  Fix spacing after Just added a space after a function definition to tidy up the code.


[comment]: 9bbe8a020a9082cbec011c8fae66bc5ffc8fe5bd

[2016-12-18 13:58:49] Mark Otto made changes to /components.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/alerts.less, /less/labels.less, /less/variables.less:  Merge pull request Added padding variable for alerts and changed customize.html


[comment]: 9108ab9fb8a5cf98b50ecd42297b8abd931c0846

[2016-12-18 13:59:01] Markus Maga made changes to /assets/css/docs.css, /components.html, /CONTRIBUTING.md, /css.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /getting-started.html, /index.html, /javascript.html, /less/alerts.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/progress-bars.less, /less/type.less, /less/utilities.less, /less/variables.less, /_includes/nav-components.html, /_includes/nav-css.html:  Added padding variable for alerts and changed customize.html Warning state


[comment]: e23906facaa63fcc97bddbd0895c301699c9e942

[2016-12-18 13:59:07] Mark Otto made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/forms.less, /_includes/nav-css.html:  Fixes - Also fixes the vertical alignment of labels in horizontal layouts on account of the recent button and input padding changes - Also changes the vertical alignment of the checkboxes and radios in horizontal forms


[comment]: 180034a4b450fb4a6567d6dbaaeb680905d798c4

[2016-12-18 13:59:38] Chris Rebert made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /js/popover.js, /js/tooltip.js, /less/button-groups.less:  tooltip.js: add missing space


[comment]: cabcd36019cb7000c537bcd8292d4905239685f7

[2016-12-18 13:59:50] Chris Rebert made changes to /css.html:  add missing ref to .btn-xs in button sizes docs


[comment]: b9c572184f18a5c228dedd41e3b93b94c8d71b7b

[2016-12-18 13:59:50] Chris Rebert made changes to /components.html:  add .btn-xs to .btn-group example


[comment]: 4bbbf774a4b36ce5f36e4a35a2e7bed807dd640b

[2016-12-18 14:00:06] liuyl made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/input-groups.less:  add line-height


[comment]: 777ae911b6d5d290675b8d90d8262fa2d355cb9e

[2016-12-18 14:00:35] Elvis Ratzlaff made changes to /less/pagination.less:  Change value for padding on pagination to variables


[comment]: a0c44329e31f4ab3f1a5ea241074f0e7bd50a3f8

[2016-12-18 14:00:37] Mark Otto made changes to /components.html, /_includes/nav-components.html:  Merge pull request add nav to media object and thumbnails


[comment]: 173dac4e54281312ebb7ff993df20caffbc56840

[2016-12-18 14:01:14] Mark Otto made changes to /-f, /10px, /1573, /2931, /3549, /4px, /800px, /887, /==, /a.out, /about, /Alert, /Alignment, /and, /belonging, /bower.json, /buttons, /CHANGELOG.md, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /dist, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs, /Extra, /Fixes, /fonts, /from, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /height, /img, /inputs, /inputs/buttons, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /large, /less, /less/buttons.less, /less/forms.less, /less/variables.less, /lg, /LICENSE, /Makefile, /nuget, /of, /on, /ones, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /regular, /Remove, /s, /Same, /slideEvent, /sm, /Smaller, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /wiki, /with, /xs, /_config.yml:  Tighten up buttons and form controls == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs Extra


[comment]: 56aedcb71397c867396455b6860d627c1efe2707

[2016-12-18 14:02:01] liuyl made changes to /components.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/button-groups.less, /_includes/nav-components.html:  add table-layout


[comment]: 521ff5c8a7c87b30de3491bfcefe4dd5f49382c4

[2016-12-18 14:02:02] Francis Brunelle made changes to /components.html, /_includes/nav-components.html:  add nav to media object and thumbnails


[comment]: 7e19b6b02ccd5417a6c2d3d418c08219773f1112

[2016-12-18 14:02:04] Mark Otto made changes to /less/theme.less:  add the theme file derp


[comment]: d9c9afa6d180001fd4ae1f8be9f330fdffc959ca

[2016-12-18 14:03:47] Mark Otto made changes to /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /javascript.html, /less/button-groups.less:  add focus to button group active button behavior


[comment]: 07dd62ed7c297c6df10f05fe62a28dda83c165e3

[2016-12-18 14:04:02] Ross Allen made changes to /.editorconfig, /.gitignore, /.travis.yml, /assets/css/docs.css, /assets/css/pygments-manni.css, /assets/js/application.js, /bootstrap/css/bootstrap-glyphicons.css, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /bootstrap/fonts/glyphiconshalflings-regular.eot, /bootstrap/fonts/glyphiconshalflings-regular.otf, /bootstrap/fonts/glyphiconshalflings-regular.svg, /bootstrap/fonts/glyphiconshalflings-regular.ttf, /bootstrap/fonts/glyphiconshalflings-regular.woff, /bootstrap/js/bootstrap.js, /bootstrap/js/bootstrap.min.js, /bower.json, /carousel/carousel.css, /carousel/index.html, /CNAME, /components.html, /composer.json, /CONTRIBUTING.md, /css.html, /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /getting-started.html, /grid/grid.css, /grid/index.html, /Gruntfile.js, /index.html, /javascript.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow/index.html, /jumbotron-narrow/jumbotron-narrow.css, /jumbotron/index.html, /jumbotron/jumbotron.css, /justified-nav/index.html, /justified-nav/justified-nav.css, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/input-groups.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /navbar-fixed-top/index.html, /navbar-fixed-top/navbar-fixed-top.css, /navbar-static-top/index.html, /navbar-static-top/navbar-static-top.css, /navbar/index.html, /navbar/navbar.css, /offcanvas/index.html, /offcanvas/offcanvas.css, /offcanvas/offcanvas.js, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin/index.html, /signin/signin.css, /starter-template/index.html, /starter-template/starter-template.css, /sticky-footer-navbar/index.html, /sticky-footer-navbar/sticky-footer-navbar.css, /sticky-footer/index.html, /sticky-footer/sticky-footer.css, /_config.yml, /_includes/ads.html, /_includes/footer.html, /_includes/header.html, /_includes/nav-components.html, /_includes/nav-css.html, /_includes/nav-customize.html, /_includes/nav-getting-started.html, /_includes/nav-javascript.html, /_includes/nav-main.html, /_includes/old-bs-docs.html, /_includes/social-buttons.html, /_layouts/customize.html, /_layouts/default.html, /_layouts/home.html:  Add jQuery + Bootstrap JS to starter template The starter template uses the Collapse component[1], which requires Bootstrap Fixes [1] http://twitter.github.io/bootstrap/javascript/


[comment]: e9b1422e8614a8f1deac08941e84d93b1c1f7d5b

[2016-12-18 14:04:29] Chris Rebert made changes to /css.html:  add commas in a couple places


[comment]: b0225c073a714c8172d6d59f9b21fc669f1cf747

[2016-12-18 14:04:31] Mark Otto made changes to /assets/css/docs.css, /css.html, /javascript.html:  add responsive images section to docs


[comment]: d149f651f2f4899113bdd9c95d88fca47b26d334

[2016-12-18 14:05:20] Ross Allen made changes to /jumbotron/index.html:  Add Bootstrap JS to make collapsible nav work This example uses the collapsible nav for smaller screen sizes, and it requires Bootstrap JS to get that functionality.


[comment]: cee5f6fbdf79a030b6aadfd0c6f8a80c43b40b24

[2016-12-18 14:05:20] Ross Allen made changes to /jumbotron/index.html, /signin/index.html:  Add new


[comment]: c8883647ae05aa80667f3ae49c5b321487491ecb

[2016-12-18 14:06:27] Mark Otto made changes to /CNAME, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.min.js, /javascript.html, /less/carousel.less, /_config.yml:  add cname


[comment]: 56404bc89b590ee48313634b0bf2be8591fae233

[2016-12-18 14:09:30] Mark Otto made changes to /components.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/panels.less:  Add /cc @leeaston


[comment]: 35aad0745645802dab39afcbf0c566aeeee34209

[2016-12-18 14:09:32] Mark Otto made changes to /css.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /less/component-animations.less, /less/forms.less, /less/mixins.less:  Add comment about opacity mixin not being used


[comment]: 217eb988b8b328369e197e616b3a7adf7b38292c

[2016-12-18 14:10:27] Jacob Thornton made changes to /customize.html, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /javascript.html, /js/tests/unit/tooltip.js, /js/tooltip.js, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/labels.less, /less/list-group.less, /less/mixins.less, /less/variables.less, /_includes/nav-customize.html:  add placement auto for tooltips + tests… kinda sad about this doe


[comment]: b0dd2f902d494f46c238e31ef3a711c11d44f501

[2016-12-18 14:11:33] Mark Otto made changes to /customize.html, /less/variables.less:  Update and add


[comment]: 13f2a68a23e426f37b9127c7838233fc4f63ffe3

[2016-12-18 14:11:40] Seth Faxon made changes to /javascript.html:  update carousel js docs to reflect leading .glyphicon https://github.com/twitter/bootstrap/pull/6342 icons section mentions the change to using glyphicon base class this adds it to the docs


[comment]: faa00629c440b45e9a151764a5518ff5691500c9

[2016-12-18 14:11:40] Jacob Thornton made changes to /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /js/tests/unit/carousel.js:  add additional carousel test


[comment]: f1009c19b31c24df871b97efa74e8e10791bb2c3

[2016-12-18 14:11:41] Jacob Thornton made changes to /dist/js/bootstrap.js, /dist/js/bootstrap.min.js, /js/alert.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/tab.js, /js/tooltip.js, /js/transition.js:  revert collapse change + add emulateTransitionEvent to catch dead css transitions


[comment]: 6d269c2ed7e035101bac75eecd1551df5004ed1f

[2016-12-18 14:12:13] Nicole made changes to /.gitignore, /carousel/index.html, /grid/index.html, /jumbotron-narrow/index.html, /jumbotron/index.html, /justified-nav/index.html, /navbar-fixed-top/index.html, /navbar-static-top/index.html, /navbar/index.html, /offcanvas/index.html, /signin/index.html, /starter-template/index.html, /sticky-footer-navbar/index.html, /sticky-footer/index.html:  add git ignore


[comment]: 4b0fa356f3c00c850ec56815f8a8e07eb927c960

[2016-12-18 14:12:53] Mark Otto made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a, /a.out, /Add, /Alert, /Alignment, /Alongside, /and, /belonging, /bower.json, /breadcrumbs, /CHANGELOG.md, /CNAME, /code, /command_file1.sh, /component, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /dist, /dist/css/bootstrap.css, /dist/css/bootstrap.min.css, /docs, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /less/breadcrumbs.less, /less/variables.less, /lg, /LICENSE, /Makefile, /nuget, /of, /out.txt, /out2.txt, /package.js, /package.json, /Place, /README.md, /Redo, /Remove, /rest, /s, /slideEvent, /sm, /some, /src, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /to, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /var, /vars, /wiki, /xs, /_config.yml:  Variables reorganization and breadcrumbs update == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement dist docs Extra


[comment]: 5e898fa2a1564f3103017874aea0c993fffe26cc

[0000-00-00 00:00:00] syed made changes to /less/breadcrumbs.less, /less/variables.less:  move breadcrumb.less inline properties and also added @color-2 missed in last commit


[comment]: 0a3722112c9dff08785689051e581857cce572de

[2016-12-18 14:13:09] Mark Otto made changes to /dist/css/bootstrap.min.css, /Makefile:  Add minified CSS to dist folder


[comment]: 1f48e837000c8c2ec701c1442fa003ab836f818f

[2016-12-18 14:13:53] Mark Otto made changes to /docs/assets/css/docs.css, /docs/css.html, /docs/customize.html, /docs/index.html, /docs/_includes/ads.html, /docs/_includes/nav-main.html, /docs/_layouts/default.html, /less/carousel.less, /less/type.less:  Merge pull request add comments to gloss Unicode codepoint hex


[comment]: 86efc140e2e245d134a8a6794fbe27bfb71abe3f

[2016-12-18 14:13:59] Chris Rebert made changes to /less/carousel.less, /less/type.less:  add comments to gloss Unicode codepoint hex


[comment]: e57758cbb453602549742360120653e08863671f

[2016-12-18 14:14:22] Mark Otto made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a, /a.out, /addition, /Alert, /Alignment, /around, /as, /belonging, /bower.json, /can, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/_includes/nav-components.html, /dropdowns, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /have, /headings,, /However,, /I, /img, /ISSUE_TEMPLATE.md, /it, /jquery.min.js, /js, /js/collapse.js, /less, /less/dropdowns.less, /less/navs.less, /less/scaffolding.less, /lg, /LICENSE, /longer, /Makefile, /No, /nuget, /of, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /Restyled, /s, /section, /since, /slideEvent, /sm, /smidge, /so, /src, /still, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /we, /well, /wiki, /with, /xs, /_config.yml:  Drop == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: d7d1c2a767987c8aec0745ea5f26ab319b55f5af

[2016-12-18 14:14:37] Mark Otto made changes to /docs/assets/css/docs.css, /docs/_includes/ads.html, /docs/_layouts/default.html, /js/modal.js, /js/tests/unit/modal.js:  add ads to v3 docs


[comment]: 3ad0cf9e9417cc86ca6d18f2d47049e9180aef99

[2016-12-18 14:14:44] Mark Otto made changes to /docs/assets/css/docs.css, /docs/customize.html, /docs/index.html, /docs/_includes/nav-main.html, /docs/_layouts/default.html:  add callouts for bootstrap 2.3.2 docs and 3.0 rc1 post


[comment]: f4b9938d8c0c23ff3b1b5e1e8fee9229d2e67bfa

[2016-12-18 14:15:06] Mark Otto made changes to /docs/getting-started.html, /docs/_includes/nav-getting-started.html:  Move license FAQs to the docs, add link to side nav


[comment]: 76063ea73967928ce648b54fb4088856d9bb32c8

[2016-12-18 14:15:12] Chris Rebert made changes to /less/mixins.less:  Add missing backtick in comment


[comment]: 88a266b800a74b8445d06ac2fcb70ab97f035dfd

[2016-12-18 14:16:11] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/tables.less:  Add tfoot back


[comment]: 6a20810ca4970a681bd34274851365af011694e3

[2016-12-18 14:16:40] Francis Brunelle made changes to /docs/assets/css/bootstrap.css, /docs/getting-started.html, /less/media.less, /less/pager.less, /less/pagination.less:  reset left padding for .media-list, .pagination and .pager


[comment]: 8cd5d0be71f51a857848b6c28b3f97dbbb838dee

[2016-12-18 14:17:03] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/components.html, /docs/css.html, /docs/index.html, /docs/javascript.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/collapse.js, /less/bootstrap.less, /less/glyphicons.less, /less/variables.less:  add docs callout for glyphicons on homepage and CSS page


[comment]: cb483b67589df7ac3ece33303b8ce944b3ac4b0e

[2016-12-18 14:17:13] Mark Otto made changes to /less/responsive-utilities.less:  Add parens so sublime picks up on syntax highlighting


[comment]: b4e0e4fee65fb50f7981d28bb875083e0da1a303

[2016-12-18 14:17:23] Julian Thilo made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Add, /Adjust, /Alert, /Alignment, /All, /and, /background-color, /belonging, /bower.json, /bs-callout-info, /callout, /callouts, /Change, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /Convert, /convert.cpp, /convert2.cpp, /Creators, /danger, /decrement, /default, /dist, /docs, /docs/assets/css/docs.css, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/getting-started.html, /docs/javascript.html, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /in, /info/warning, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /less/code.less, /less/forms.less, /less/navs.less, /less/scaffolding.less, /lg, /LICENSE, /Makefile, /match, /new, /nuget, /of, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /s, /slideEvent, /sm, /some, /src, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /to, /tone, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /warning, /wiki, /xs, /_config.yml:  Adjust info callout, add callouts to docs == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: a87ea9345beced2cea2009362c9aead9a2510e09

[2016-12-18 14:23:52] Julian Thilo made changes to /docs/getting-started.html, /docs/javascript.html, /less/responsive-utilities.less:  Add IDs, adjust text


[comment]: 0f0e7fc3769c70525f21d50988041534a8efcc81

[2016-12-18 14:23:54] Julian Thilo made changes to /docs/javascript.html:  Add a link to the mailing list for JS help


[comment]: 30e5e89fac222d8e662b998134198dc8fb880411

[2016-12-18 14:23:55] Julian Thilo made changes to /docs/getting-started.html:  Add callout to docs: LESS compiler support


[comment]: abb112173e26c6785ee472ee3fa41bd06e16e1cc

[2016-12-18 14:23:55] Julian Thilo made changes to /docs/javascript.html:  Add callout to docs: 3rd-party libs not supported


[comment]: 9ed5b5e6534b45f29f318d983a7e09be1f7ac946

[2016-12-18 14:23:56] Luis Hdez made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  Fix line breaks on add-ons with spaces


[comment]: 0dffb03c0b235625fc00b8914ea4ad4a961c33c0

[0000-00-00 00:00:00] Mark Otto made changes to /.travis.yml, /bootstrap/bootstrap.css, /bower.json, /carousel.html, /CHANGELOG.md, /CNAME, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/social-buttons.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin.html, /starter-template/example.css, /starter-template/index.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add gitignore and editorconfig


[comment]: bd2295014d52466b15a43de7041fc62379c4d33b

[2016-12-18 14:24:56] Mark Otto made changes to /.editorconfig, /.gitignore, /.travis.yml, /bootstrap/bootstrap.css, /bower.json, /carousel.html, /CHANGELOG.md, /CNAME, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/social-buttons.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin.html, /starter-template/example.css, /starter-template/index.html, /starter-template/README.md, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Merge pull request Reset left padding for .carousel-indicators


[comment]: 471c409a121870ece95e729e881df97ebf8ad943

[2016-12-18 14:25:09] Mark Otto made changes to /.editorconfig, /.gitignore, /.travis.yml, /bootstrap/bootstrap.css, /bower.json, /carousel.html, /CHANGELOG.md, /CNAME, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/social-buttons.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin.html, /starter-template/example.css, /starter-template/index.html, /starter-template/README.md, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Add basic readme


[comment]: 7fd121fecb0e5b2774a2c1486d61f95b298035aa

[2016-12-18 14:25:22] Francis Brunelle made changes to /.editorconfig, /.gitignore, /.travis.yml, /bootstrap/bootstrap.css, /bower.json, /carousel.html, /CHANGELOG.md, /CNAME, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/social-buttons.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin.html, /starter-template/example.css, /starter-template/index.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Reset left padding for .carousel-indicators


[comment]: 2ba3b47dc697bdcb69b2100d664c51d69c453010

[2016-12-18 14:25:50] Aristeides Stathopoulos made changes to /less/navbar.less:  Update navbar.less navbar padding-left and padding-right should be calculated from the grid-gutter-width variable.


[comment]: b0e943399df374b03f9ed5f676f33e42f5e53a74

[2016-12-18 14:25:51] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/list-group.less, /less/navbar.less:  Improve alignment of navbar brand and fix up left padding on list groups


[comment]: eba9b4de6c5d2dfe49ba6d2484307b1d6542620a

[2016-12-18 14:25:52] Mark Otto made changes to /docs/assets/css/docs.css:  Reset padding on homepage links


[comment]: eee719f608cd0e1fe9db7cd1206b1d4dc2078bd5

[2016-12-18 14:25:57] Mark Otto made changes to /docs/components.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /less/bootstrap.less, /less/forms.less, /less/glyphicons.less, /less/type.less, /less/variables.less:  Merge pull request Fixes broken layout for .input-group-addons within .input-large. Follows...


[comment]: cd09f3213ba2e07b988708dec6b888f95660b0f9

[2016-12-18 14:26:24] Luis Hdez made changes to /.editorconfig, /.gitignore, /.travis.yml, /bootstrap/bootstrap.css, /bower.json, /carousel.html, /CHANGELOG.md, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/nav-components.html, /docs/_includes/nav-css.html, /docs/_includes/nav-customize.html, /docs/_includes/nav-getting-started.html, /docs/_includes/nav-javascript.html, /docs/_includes/nav-main.html, /docs/_includes/social-buttons.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/affix.js, /js/alert.js, /js/button.js, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/modal.js, /js/popover.js, /js/scrollspy.js, /js/tab.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/affix.js, /js/tests/unit/alert.js, /js/tests/unit/button.js, /js/tests/unit/carousel.js, /js/tests/unit/collapse.js, /js/tests/unit/dropdown.js, /js/tests/unit/modal.js, /js/tests/unit/phantom.js, /js/tests/unit/popover.js, /js/tests/unit/scrollspy.js, /js/tests/unit/tab.js, /js/tests/unit/tooltip.js, /js/tests/unit/transition.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /js/tooltip.js, /js/transition.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png, /signin.html, /starter-template/example.css, /starter-template/index.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Add heading font family variable


[comment]: 14273cd53d6970c1bb7033659b5a7293c4d79dae

[2016-12-18 14:26:37] Mark Otto made changes to /screenshots/carousel.png, /screenshots/grid.png, /screenshots/jumbotron-narrow.png, /screenshots/justified-nav.png, /screenshots/marketing.png, /screenshots/navbar-fixed-top.png, /screenshots/navbar-static-top.png, /screenshots/navbar.png, /screenshots/offcanvas.png, /screenshots/signin.png, /screenshots/starter.png, /screenshots/sticky-footer-navbar.png, /screenshots/sticky-footer.png:  add example screenshots dir


[comment]: 98a8eaffc00482caf68812fd0b4f65422caa8045

[2016-12-18 14:28:04] Kurt MacDonald made changes to /docs/css.html:  Add missing property to form-horizontal docs


[comment]: 546d40a143539ecc4205ea4a9f5640572a2d6833

[2016-12-18 14:28:05] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/responsive-utilities.less:  Add support for


[comment]: c6c3009dd0a801425c1a083f256222877d5b4dcf

[2016-12-18 14:30:13] Mark Otto made changes to /README.md:  Add note about Jekyll version per


[comment]: 4436e727ed52e45db2f5db9bf4efcea4ba8c64c3

[2016-12-18 14:30:27] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/type.less:  Properly unstyle the Also add better comments


[comment]: b0d202455d9d604050768b512ff96d3b65329867

[2016-12-18 14:30:29] Edgar Schnueriger made changes to /less/forms.less, /less/variables.less:  Fixes broken layout for .input-group-addons within .input-large. Follows 6ce154c7ed64f3821cc7d6cbb0bfcf65b25f1b49


[comment]: 254eba37b23e0bd9c6db23c4171ea27d8ece8109

[2016-12-18 14:31:40] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/getting-started.html, /docs/_includes/nav-css.html, /docs/_layouts/default.html, /less/grid.less, /less/mixins.less:  Merge pull request Set validation states also for addons


[comment]: eb21410cc8ad61db1656445d1e74e9e2937229d5

[2016-12-18 14:31:41] Mark Otto made changes to /docs/_includes/nav-css.html:  add new grid subnav link


[comment]: df5ddeb7cc3b71c96b691e073c252690679dd4ea

[2016-12-18 14:32:04] William Ghelfi made changes to /docs/assets/css/bootstrap.css, /docs/css.html, /less/mixins.less:  Set validation states also for addons


[comment]: 7cbb1c0452a1d9904f7655aea78644def85b7f2e

[2016-12-18 14:33:35] Jacob Thornton made changes to /js/carousel.js:  add data-ride=carousel support for starting carousel on load


[comment]: f3e45c37780b12a3fa96e7d4578f38a883cba9a0

[2016-12-18 14:33:37] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /js/carousel.js, /js/collapse.js, /js/dropdown.js, /js/scrollspy.js, /js/tests/unit/dropdown.js, /less/forms.less, /less/mixins.less:  add show/shown hide/hidden events to dropdown + update dropdown links for testing + catch a few missed namespace things


[comment]: 79666385f761bd27a31fc363fa26cdbe5b037017

[2016-12-18 14:33:39] Robert Burns made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  Use base padding for input-group-addon class


[comment]: 52a348aa3f5e06e6429f386002f653dac7a35a99

[2016-12-18 14:33:44] Julian Thilo made changes to /docs/assets/css/docs.css, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/customize.html, /docs/_includes/nav-customize.html, /docs/_layouts/default.html, /js/tooltip.js:  Bring the customizer up to speed I reworked the customizer to match the new docs layout and include all newly added variables, etc. Would be glad to keep an eye on Customize and update it as v3 changes. Help blocks in my new version need some more work, too, so this is just a basis.


[comment]: 19de2e86035746b4cda13d4e3860bc549b4f4841

[2016-12-18 14:35:45] fat made changes to /js/tooltip.js:  add bs- prefix to tooltip


[comment]: 28a081cb20d4e9544967e7c6d5ab31ff4ad68862

[2016-12-18 14:36:25] Mark Otto made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /and, /approach, /belonging, /bower.json, /buttons, /changed, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /components, /composer.json, /CONTRIBUTING.md, /controls, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/components.html, /docs/css.html, /Dropped, /Extra, /fonts, /form, /fuck, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /holy, /horizontal, /img, /improved, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /large, /less, /less/buttons.less, /less/forms.less, /less/pagination.less, /less/type.less, /less/variables.less, /lg, /LICENSE, /Makefile, /new, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /Removed, /s, /separate, /sizing, /slideEvent, /sm, /small, /src, /such, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /useless, /variables, /vertical, /were, /wiki, /with, /xs, /_config.yml:  Overhaul form control and button sizing, and some type styles == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 1d8ff36afa73ac086004962ec2f3d02148f8a201

[2016-12-18 14:36:48] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /less/panels.less, /less/variables.less:  Add .panel-footer


[comment]: cd2d7b5d1738aed211bf257de9094b192d0ac56f

[2016-12-18 14:36:54] Julian Thilo made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a, /a.out, /Alert, /Alignment, /been, /belonging, /bower.json, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /deprecated., /dist, /docs, /docs/components.html, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /has, /img, /ISSUE_TEMPLATE.md, /item, /jquery.min.js, /js, /less, /lg, /LICENSE, /list, /Makefile, /nuget, /on, /out.txt, /out2.txt, /package.js, /package.json, /pull-*, /README.md, /s, /search, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /Using, /wiki, /won, /xs, /_config.yml:  add detail to navbar component alignment section == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 6dee7d5abe42f726bec27e650c123fdeaed27f74

[2016-12-18 14:38:07] Mark Otto made changes to /less/accordion.less, /less/breadcrumbs.less, /less/code.less, /less/mixins.less, /less/pager.less, /less/pagination.less, /less/tables.less:  Merge pull request Fix component margin and padding values to use @line-height-computed


[comment]: 94cc3335536507124451de1c9ec673f7dfcb5c2a

[2016-12-18 14:38:09] Aaron made changes to /docs/index.html, /less/accordion.less, /less/breadcrumbs.less, /less/code.less, /less/mixins.less, /less/pager.less, /less/pagination.less, /less/tables.less:  Fix component margin and padding values to use @line-height-computed


[comment]: 6fba68eb8b036fad1bc4f33484889cccf2480bff

[2016-12-18 14:38:21] Mark Otto made changes to /-f, /1.5, /1.5,, /1573, /20px, /2931, /3549, /800px, /887, /==, /@line-height-base,, /@line-height-computed, /a, /a.out, /Alert, /Alignment, /and, /as, /base, /belonging, /bit, /bower.json, /by, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /components, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decimals, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/components.html, /docs/css.html, /docs/_includes/nav-components.html, /Extra, /font-size, /fonts, /for, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /headings, /img, /in, /instead, /Introduce, /ISSUE_TEMPLATE.md, /it, /jquery.min.js, /js, /less, /less/alerts.less, /less/button-groups.less, /less/forms.less, /less/glyphicons.less, /less/navbar.less, /less/progress-bars.less, /less/type.less, /less/variables.less, /lg, /LICENSE, /Makefile, /margin, /multiplies, /new, /nuget, /of, /on, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /rounding, /s, /scale, /slideEvent, /sm, /some, /src, /takes, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /twbs, /twerking, /typographic, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /unitless, /update, /use, /value,, /well--required, /which, /wiki, /xs, /_config.yml:  Unitless line-height == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 9013ff002adcf2f7a3bfe2d60329649fc159204a

[2016-12-18 14:40:22] William Ghelfi made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/examples/bootstrap-offcanvas.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add offcanvas layout example based on bradfrost/this-is-responsive


[comment]: 5e033dcc20d63533f7b3073b8aff169d3a2c983c

[2016-12-18 14:40:33] William Ghelfi made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add offcanvas layout example based on bradfrost/this-is-responsive


[comment]: 01d0cf22abb5345548b01e2e48310057d234b234

[2016-12-18 14:41:26] William Ghelfi made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-offcanvas.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/examples/bootstrap-offcanvas.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/offcanvas.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add offcanvas layout example based on bradfrost/this-is-responsive


[comment]: 18be5f6d422e1b456a368853abd60aa345558dfb

[2016-12-18 14:41:38] William Ghelfi made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /offcanvas.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add offcanvas layout example based on bradfrost/this-is-responsive


[comment]: 1bce9b295d9f032c3728c994da6872f30efb8160

[2016-12-18 14:42:58] Mark Otto made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Merge pull request Use padding instead of


[comment]: 0959a78ff17023d25efd552e214b9891cff92aea

[2016-12-18 14:43:11] Mark Otto made changes to /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html:  Merge pull request Use padding instead of


[comment]: 94792b9dae3800e739e0036d45a276c3127b103d

[2016-12-18 14:43:41] Mark Otto made changes to /-f, /.navbar-btn, /.navbar-form, /1573, /2931, /3549, /800px, /887, /==, /a, /a.out, /Add, /Alert, /Alignment, /Also, /an, /and, /any, /as, /belonging, /bower.json, /button, /buttons, /by, /calculated, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /detailing, /dist, /dividing, /docs, /docs/docs.html, /docs/_includes/docs-nav.html, /element, /Extra, /fonts, /for, /form, /from, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /height, /ids, /img, /in, /input, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /less/navbar.less, /lg, /LICENSE, /Makefile, /margin,, /method, /more, /nav, /navbar,, /navbars,, /nuget, /of, /other, /out.txt, /out2.txt, /outside, /package.js, /package.json, /README.md, /s, /Same, /section, /sections, /side, /slideEvent, /sm, /src, /subtracting, /temp.sh, /temp.txt, /the, /Those, /Timeout,, /to, /top, /twbs, /two, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /unlinked, /unmentioned, /use,, /uses, /wiki, /xs, /_config.yml:  Improve buttons in navbars == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: a4f2c9e156ed52e24ea779b8ef4a32adfb124444

[2016-12-18 14:44:06] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/index.html, /less/forms.less, /README.md:  add customizer link to docs homepage


[comment]: a0aaa222a66b2587ac68c4c6fcee4c6b0f3453bf

[2016-12-18 14:44:18] Kevin Ingersoll made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Use padding instead of


[comment]: 07117f97b6a156d1ddff0292c907599fb33d602a

[2016-12-18 14:44:30] Kevin Ingersoll made changes to /.editorconfig, /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/grid.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /grid.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Use padding instead of


[comment]: f8fd524def9b0960403495c5183f0e1c616a82b4

[2016-12-18 14:44:55] Mark Otto made changes to /docs/docs.html:  add the fade class to the default modal docs


[comment]: 0780faad45d106fbe8bd0de64e1cdfb3d6117d0e

[2016-12-18 14:44:56] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/navbar.less:  make that left/right padding, not top/bottom on navbar


[comment]: 69f5447afab3209cee5f96097447df058084d1c3

[2016-12-18 14:44:57] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/navbar.less:  add back bottom margin to navbars


[comment]: 447be1b3264eac4b22edc1584a6cb6f098bb2d7c

[2016-12-18 14:45:27] Robert Burns made changes to /docs/assets/css/bootstrap.css, /less/breadcrumbs.less:  Cleanup breadcrumb divider last item Modify to hide both padding and leading/trailing whitespace Thanks to https://github.com/holic for suggestion


[comment]: 2ffa0e44094ab67e23fb1642d6b1b8d269d3a2f1

[2016-12-18 14:46:07] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/responsive-utilities.less, /less/variables.less:  Add maximum bounds variables for so our responsive utilities don


[comment]: 270db6f55e4c86b0375e32fa3d6eba4038aa15fb

[2016-12-18 14:46:12] Artur Kwiatkowski made changes to /less/labels.less:  - changed comments - added hover and focus state for [href] color variations


[comment]: cc15c0e76913c479a848bc3fecffba6417d77dd8

[2016-12-18 14:49:01] jeremydenoun made changes to /.gitignore, /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-grid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/grid.html, /docs/examples/hero.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/labels.less, /less/layouts.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md, /_config.yml:  Fix flickering on progress bar width update Issue visible on lastest version of Chrome Browser Fixed with addition of .backface-visibility


[comment]: 2b228bae60d652f07c38e5e52fa976e67ac2e99c

[2016-12-18 14:50:09] Julian Thilo made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Add, /advices, /Alert, /Alignment, /belonging, /bower.json, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /Convert, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dependencies, /dist, /docs, /docs/docs.html, /Extra, /Fixed, /fonts, /for, /for:, /form, /Gemfile, /Gemfile.lock, /general, /grunt, /Gruntfile.js, /img, /in, /inline, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /lg, /LICENSE, /Makefile, /more, /navbar-fixed-, /Note, /nuget, /on, /out.txt, /out2.txt, /package.js, /package.json, /padding, /plugin, /README.md, /Required, /s, /sidenotes, /slideEvent, /sm, /small, /src, /tag, /temp.sh, /temp.txt, /text, /the, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /wiki, /xs, /_config.yml:  More work on the sidenotes == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: ae98f1803f09fae7e427075f99c19d218d68f46c

[2016-12-18 14:50:38] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/modals.less, /less/variables.less:  add modal variables and tweak padding for min-height on modal title


[comment]: fedf4c5677811109f8feac2255b1e1c300fc4b4f

[2016-12-18 14:52:38] Mark Otto made changes to /docs/docs.html, /less/jumbotron.less:  Merge pull request Update docs to add warning about accessibility implications of using icons without any text


[comment]: eadfa59d92ad8bd898b2586056fbbf55906e1420

[2016-12-18 14:52:44] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/docs.html, /docs/_includes/docs-nav.html, /less/grid.less, /less/mixins.less:  Add small grid for phones and tablets


[comment]: a0726e605f0fdf5bbe83c149b18b4b238dbc61d8

[2016-12-18 14:55:35] Mark Otto made changes to /docs/docs.html:  add type attr


[comment]: 994e36806c9a09760e7ac72c507d1de8a9beffe0

[2016-12-18 14:56:14] Robert Burns made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Add carousel indicators to example


[comment]: 1816483baa9de59dc1ea0cec67fcbd00b28c6b79

[2016-12-18 14:56:26] Robert Burns made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/customize.html, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  Add carousel indicators to example


[comment]: d8b3e48e1450bc0c49548c6cbd1139f7910b1c00

[2016-12-18 14:56:53] Mark Otto made changes to /docs/docs.html:  add proper markup to list group in panels section


[comment]: 2f8deea95ac246455a11511963ded2b63e963922

[2016-12-18 14:56:53] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/docs.html, /less/panels.less, /less/variables.less:  add .panel-primary


[comment]: 4df128264b766cc256d23f2e202994df0a516dcf

[2016-12-18 14:57:52] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  add some container padding for examples


[comment]: b96ab36d384752c42947297ce3a2d1f0ba941c0a

[2016-12-18 14:58:05] Mark Otto made changes to /docs/assets/css/docs.css, /docs/examples/signin.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /less/breadcrumbs.less:  add some container padding for examples


[comment]: 85cd847e472cc39f9b41af1312d34341779a480b

[2016-12-18 14:58:19] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  actually readd the padding and set it to smaller amount for narrow viewports


[comment]: 6c1ed5638b92b79c07a324268be204138812a048

[2016-12-18 14:58:31] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  actually readd the padding and set it to smaller amount for narrow viewports


[comment]: f8d78eba5cb1c93373a9f185e1c4a682052907c3

[2016-12-18 14:58:43] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-navbar-fixed-top.png, /docs/assets/img/examples/bootstrap-example-navbar-static-top.png, /docs/assets/img/examples/bootstrap-example-navbar.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/docs.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/index.html, /docs/_includes/colophon.html, /docs/_includes/docs-nav.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /docs/_layouts/home.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/list-group.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/panels.less, /less/popovers.less, /less/print.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  remove padding form sign in form example


[comment]: 70ba9a880e55a4607c413671c99926f7bba9362e

[2016-12-18 14:58:56] Mark Otto made changes to /docs/examples/signin.html:  remove padding form sign in form example


[comment]: 40f671a531a06facd0265b1d2c99453eb7e9dda8

[2016-12-18 14:58:57] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/docs.html:  add basic back to top link via affix


[comment]: 2a9604fdd297fee6661561d1ccf7922b4d599641

[0000-00-00 00:00:00] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/docs.html, /docs/_includes/docs-nav.html, /less/bootstrap.less, /less/list-group.less, /less/panels.less, /less/variables.less:  add list group component


[comment]: 88141252595b3875ac001741aa77c7905aac942c

[2016-12-18 14:59:42] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/docs.html, /docs/_includes/docs-nav.html:  Add subnav support to CSS section


[comment]: 23d7215dbe6f075436fd13ef5376419143a079f5

[2016-12-18 14:59:43] Mark Otto made changes to /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /js/bootstrap-scrollspy.js:  Modify scrollspy to add .active to all parent li items /cc @fat


[comment]: 9f59648702787dd6622e63d3103c815adfb44526

[2016-12-18 14:59:46] Mark Otto made changes to /docs/docs.html:  add link to github project on getting started section


[comment]: 2ebc060795aad6b64923d65426858b6e90cb2131

[2016-12-18 14:59:46] Mark Otto made changes to /docs/assets/css/docs.css:  mo padding on side nav links


[comment]: efbf8373a5060b2c9b4d97cdfd2c288124d339c6

[2016-12-18 15:03:41] Mark Otto made changes to /-f, /.active, /.btn, /1573, /2931, /3549, /800px, /887, /==, /@fat, /a.out, /Add, /Alert, /Alignment, /All, /and, /belonging, /bower.json, /buttons, /by, /Change, /CHANGELOG.md, /checkbox, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /controls, /convert.cpp, /convert2.cpp, /Creators, /CSS, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/javascript.html, /elements, /examples, /Extra, /fonts, /for, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /Had, /highlighting, /HTML, /img, /in, /ISSUE_TEMPLATE.md, /javascript, /jquery.min.js, /js, /label, /less, /less/button-groups.less, /less/mixins.less, /lg, /LICENSE, /Makefile, /needs, /nested, /nuget, /on, /out.txt, /out2.txt, /package.js, /package.json, /plugin, /proper, /radio, /README.md, /reflect, /s, /slideEvent, /sm, /src, /state, /still, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /Updated, /uses, /wiki, /with, /within, /xs, /_config.yml:  Use form elements in checkbox and radio button groups == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 61174c3c1d6bc0bcdfdf5e59ef78936d63d30a37

[2016-12-18 15:08:28] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /CHANGELOG.md, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/example-8020select.jpg, /docs/assets/img/example-sites/example-adoptahydrant.jpg, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-codecademy.jpg, /docs/assets/img/example-sites/example-delicious.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-divshot.jpg, /docs/assets/img/example-sites/example-easel.jpg, /docs/assets/img/example-sites/example-fleetio.jpg, /docs/assets/img/example-sites/example-gathercontent.jpg, /docs/assets/img/example-sites/example-gosquared.jpg, /docs/assets/img/example-sites/example-jetstrap.jpg, /docs/assets/img/example-sites/example-jshint.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-synco.jpg, /docs/assets/img/example-sites/example-tonx.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/labels.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar-fixed-top.html, /navbar-static-top.html, /navbar.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /_config.yml:  moved examples added


[comment]: 5b3b11c02a107573e6ff3e7a8da907792f6716f8

[2016-12-18 15:08:41] Mark Otto made changes to /docs/examples/navbar-fixed-top.html, /docs/examples/navbar-static-top.html, /docs/examples/navbar.html:  moved examples added


[comment]: 722ba5f2278f1163230e2a68f53895ae482a5a76

[2016-12-18 15:09:26] Tom Pietschker made changes to /docs/gallery.html:  added missing slash in the src for Gather Content


[comment]: f6ec2c5dac371b0b1d56abd65be548ee5ed075c8

[2016-12-18 15:09:46] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /less/badges.less, /less/bootstrap.less, /less/counters.less:  Drop the recently added .counter class for .badge


[comment]: 36aec5e484ae90fa427dae94814891d7d23f772c

[2016-12-18 15:11:17] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/navbar.less:  decrease top/bottom padding a bit in mobile fixed navbars


[comment]: 077b70112f50204bda57da3590633cb5ab1fdc20

[2016-12-18 15:11:58] Mark Otto made changes to /README.md:  add note to readme about fubared npm installs


[comment]: 5fecb4a9f40cc6d5af9e766ec6999dd9174f226c

[2016-12-18 15:12:37] Mark Otto made changes to /docs/javascript.html:  add visibility note to docs about captions


[comment]: 6d048471c47ed740453c01252ad62a42e185cb46

[2016-12-18 15:12:43] Mark Otto made changes to /-f, /.gitignore, /.travis.yml, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /belonging, /bower.json, /carousel.html, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /component.json, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/pygments-manni.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/example-8020select.jpg, /docs/assets/img/example-sites/example-adoptahydrant.jpg, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-codecademy.jpg, /docs/assets/img/example-sites/example-delicious.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-divshot.jpg, /docs/assets/img/example-sites/example-easel.jpg, /docs/assets/img/example-sites/example-fleetio.jpg, /docs/assets/img/example-sites/example-gathercontent.jpg, /docs/assets/img/example-sites/example-gosquared.jpg, /docs/assets/img/example-sites/example-jetstrap.jpg, /docs/assets/img/example-sites/example-jshint.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-synco.jpg, /docs/assets/img/example-sites/example-tonx.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer-navbar.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/_includes/colophon.html, /docs/_includes/footer.html, /docs/_includes/header.html, /docs/_includes/masthead.html, /docs/_includes/navbar.html, /docs/_layouts/default.html, /docs/_layouts/example.html, /Extra, /fonts, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /lg, /LICENSE, /Makefile, /mobile, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /s, /signin.html, /slideEvent, /sm, /src, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /temp.sh, /temp.txt, /they, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /wiki, /xs, /_config.yml:  Re-add carousel captions as optional == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: b688d8dcd4f55fffa567597f4bd9b974ec9546e6

[2016-12-18 15:13:32] Mark Otto made changes to /docs/assets/css/docs.css:  More accurate padding for fixed navbars at


[comment]: b57c20a0572c56d629438e0a7c7371b3b57c4e8f

[2016-12-18 15:15:57] Mark Otto made changes to /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/_layouts/default.html, /Makefile, /package.json, /_config.yml, /_gh_pages/assets/css/bootstrap.css, /_gh_pages/assets/css/docs.css, /_gh_pages/assets/css/old_docs.css, /_gh_pages/assets/fonts/glyphiconshalflings-regular.eot, /_gh_pages/assets/fonts/glyphiconshalflings-regular.otf, /_gh_pages/assets/fonts/glyphiconshalflings-regular.svg, /_gh_pages/assets/fonts/glyphiconshalflings-regular.ttf, /_gh_pages/assets/fonts/glyphiconshalflings-regular.woff, /_gh_pages/assets/ico/apple-touch-icon-114-precomposed.png, /_gh_pages/assets/ico/apple-touch-icon-144-precomposed.png, /_gh_pages/assets/ico/apple-touch-icon-57-precomposed.png, /_gh_pages/assets/ico/apple-touch-icon-72-precomposed.png, /_gh_pages/assets/ico/favicon.ico, /_gh_pages/assets/ico/favicon.png, /_gh_pages/assets/img/bootstrap-docs-readme.png, /_gh_pages/assets/img/bootstrap-mdo-sfmoma-01.jpg, /_gh_pages/assets/img/bootstrap-mdo-sfmoma-02.jpg, /_gh_pages/assets/img/bootstrap-mdo-sfmoma-03.jpg, /_gh_pages/assets/img/bs-docs-bootstrap-features.png, /_gh_pages/assets/img/bs-docs-masthead-pattern.png, /_gh_pages/assets/img/bs-docs-responsive-illustrations.png, /_gh_pages/assets/img/bs-docs-twitter-github.png, /_gh_pages/assets/img/example-sites/example-8020select.jpg, /_gh_pages/assets/img/example-sites/example-adoptahydrant.jpg, /_gh_pages/assets/img/example-sites/example-athey-creek.jpg, /_gh_pages/assets/img/example-sites/example-breakingnews.jpg, /_gh_pages/assets/img/example-sites/example-codecademy.jpg, /_gh_pages/assets/img/example-sites/example-delicious.jpg, /_gh_pages/assets/img/example-sites/example-desk.jpg, /_gh_pages/assets/img/example-sites/example-divshot.jpg, /_gh_pages/assets/img/example-sites/example-easel.jpg, /_gh_pages/assets/img/example-sites/example-fleetio.jpg, /_gh_pages/assets/img/example-sites/example-gathercontent.jpg, /_gh_pages/assets/img/example-sites/example-gosquared.jpg, /_gh_pages/assets/img/example-sites/example-jetstrap.jpg, /_gh_pages/assets/img/example-sites/example-jshint.jpg, /_gh_pages/assets/img/example-sites/example-jumpstart-ui.jpg, /_gh_pages/assets/img/example-sites/example-karma.jpg, /_gh_pages/assets/img/example-sites/example-kippt.jpg, /_gh_pages/assets/img/example-sites/example-metrotwit.jpg, /_gh_pages/assets/img/example-sites/example-soundready.jpg, /_gh_pages/assets/img/example-sites/example-synco.jpg, /_gh_pages/assets/img/example-sites/example-tonx.jpg, /_gh_pages/assets/img/example-sites/example-twitter-translation-center.jpg, /_gh_pages/assets/img/examples/bootstrap-example-carousel.png, /_gh_pages/assets/img/examples/bootstrap-example-fluid.png, /_gh_pages/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /_gh_pages/assets/img/examples/bootstrap-example-justified-nav.png, /_gh_pages/assets/img/examples/bootstrap-example-marketing.png, /_gh_pages/assets/img/examples/bootstrap-example-signin.png, /_gh_pages/assets/img/examples/bootstrap-example-starter.png, /_gh_pages/assets/img/examples/bootstrap-example-sticky-footer.png, /_gh_pages/assets/img/examples/browser-icon-chrome.png, /_gh_pages/assets/img/examples/browser-icon-firefox.png, /_gh_pages/assets/img/examples/browser-icon-safari.png, /_gh_pages/assets/img/examples/slide-01.jpg, /_gh_pages/assets/img/examples/slide-02.jpg, /_gh_pages/assets/img/examples/slide-03.jpg, /_gh_pages/assets/img/grid-baseline-20px.png, /_gh_pages/assets/js/application.js, /_gh_pages/assets/js/bootstrap-affix.js, /_gh_pages/assets/js/bootstrap-alert.js, /_gh_pages/assets/js/bootstrap-button.js, /_gh_pages/assets/js/bootstrap-carousel.js, /_gh_pages/assets/js/bootstrap-collapse.js, /_gh_pages/assets/js/bootstrap-dropdown.js, /_gh_pages/assets/js/bootstrap-modal.js, /_gh_pages/assets/js/bootstrap-popover.js, /_gh_pages/assets/js/bootstrap-scrollspy.js, /_gh_pages/assets/js/bootstrap-tab.js, /_gh_pages/assets/js/bootstrap-tooltip.js, /_gh_pages/assets/js/bootstrap-transition.js, /_gh_pages/assets/js/bootstrap-typeahead.js, /_gh_pages/assets/js/bootstrap.js, /_gh_pages/assets/js/bootstrap.min.js, /_gh_pages/assets/js/google-code-prettify/prettify.css, /_gh_pages/assets/js/google-code-prettify/prettify.js, /_gh_pages/assets/js/holder/holder.js, /_gh_pages/assets/js/html5shiv.js, /_gh_pages/assets/js/jquery.js, /_gh_pages/assets/js/README.md, /_gh_pages/assets/js/respond/respond.min.js, /_gh_pages/components/index.html, /_gh_pages/css/index.html, /_gh_pages/customize/index.html, /_gh_pages/examples/carousel.html, /_gh_pages/examples/fluid.html, /_gh_pages/examples/jumbotron-narrow.html, /_gh_pages/examples/jumbotron.html, /_gh_pages/examples/justified-nav.html, /_gh_pages/examples/signin.html, /_gh_pages/examples/starter-template.html, /_gh_pages/examples/sticky-footer-navbar.html, /_gh_pages/examples/sticky-footer.html, /_gh_pages/gallery/index.html, /_gh_pages/getting-started/index.html, /_gh_pages/index.html, /_gh_pages/javascript/index.html:  Restore gallery page, add active nav class jankitude, auto regenerate docs on file save


[comment]: 30fd4be093e09c639db005342a07f347eecf6a37

[2016-12-18 15:18:48] Mark Otto made changes to /CHANGELOG.md, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /js/bootstrap-typeahead.js:  add 2.3 changelog section


[comment]: cdb2147b132792dd29628055d0fd753ad6bf59a0

[2016-12-18 15:19:09] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-8020select.jpg, /docs/assets/img/example-sites/example-adoptahydrant.jpg, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-codecademy.jpg, /docs/assets/img/example-sites/example-delicious.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-divshot.jpg, /docs/assets/img/example-sites/example-easel.jpg, /docs/assets/img/example-sites/example-fleetio.jpg, /docs/assets/img/example-sites/example-gathercontent.jpg, /docs/assets/img/example-sites/example-gosquared.jpg, /docs/assets/img/example-sites/example-jetstrap.jpg, /docs/assets/img/example-sites/example-jshint.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-synco.jpg, /docs/assets/img/example-sites/example-tonx.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/hero.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-tooltip.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/tests/new-modal.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add new modal to docs example


[comment]: 4270496e8a02085e13ab5335eacbd1e1b6b8ad65

[2016-12-18 15:20:52] Mark Otto made changes to /docs/assets/img/example-sites/example-codecademy.jpg, /docs/gallery.html, /docs/templates/pages/gallery.mustache:  add codecademy to gallery


[comment]: fb1db88256d94bf1844c2fcdb34fc98a76c313fb

[2016-12-18 15:20:55] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-8020select.jpg, /docs/assets/img/example-sites/example-adoptahydrant.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-delicious.jpg, /docs/assets/img/example-sites/example-divshot.jpg, /docs/assets/img/example-sites/example-easel.jpg, /docs/assets/img/example-sites/example-fleetio.jpg, /docs/assets/img/example-sites/example-gathercontent.jpg, /docs/assets/img/example-sites/example-gosquared.jpg, /docs/assets/img/example-sites/example-jetstrap.jpg, /docs/assets/img/example-sites/example-jshint.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-synco.jpg, /docs/assets/img/example-sites/example-tonx.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/gallery.html, /docs/index.html, /docs/templates/pages/gallery.mustache, /docs/templates/pages/index.mustache:  Update homepage examples, add hella new sites to gallery


[comment]: b1f1d7871fb4eaf0418a8ff4e626aa3dda0d4049

[2016-12-18 15:24:27] Mark Otto made changes to /CHANGELOG.md, /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/hero.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Add changelog file to repo instead of relying on the wiki


[comment]: d2ea2cdeddbfda468f9d972e7d76c29525bd7cd5

[2016-12-18 15:25:52] Mark Otto made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-jumbotron-narrow.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/jumbotron-narrow.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add horizontal-three-color gradient test


[comment]: 24f0505bde5df08e9e7dd5b96bf0abeaab10901d

[2016-12-18 15:28:49] Gil Barbara made changes to /.gitignore, /.travis.yml, /carousel.html, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /fluid.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron-narrow.html, /jumbotron.html, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html:  Update input-group-addon for input sizes


[comment]: c16aee941fae409e268a910a7a60fe738112ea63

[2016-12-18 15:30:47] Mark Otto made changes to /+768px, /-f, /.gitignore, /.travis.yml, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Add, /Alert, /Alignment, /an, /and, /at, /belonging, /body, /bower.json, /can, /carousel.html, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /comments, /component.json, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /copy, /Creators, /CSS, /decrement, /default, /dist, /div, /docs, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/html5shiv.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /Extra, /fluid.html, /fonts, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /footer, /for, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /height, /hella, /ideal, /img, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /jumbotron, /jumbotron.html, /justified-nav.html, /less, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /lg, /LICENSE, /Makefile, /margin, /marketing, /marketing-narrow.html, /navbar,, /nuget, /of, /on, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /reduce, /responsive, /s, /set, /signin.html, /slideEvent, /sm, /so, /some, /src, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html, /temp.sh, /temp.txt, /then, /Those, /Timeout,, /to, /top, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /views, /we, /wiki, /Wrap, /xs, /_config.yml:  Refactor jumbotron example: == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: dfdf343825f7690ed5545236522307ade37f9c5a

[2016-12-18 15:31:18] Mark Otto made changes to /+768px, /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Add, /Alert, /Alignment, /an, /and, /at, /belonging, /body, /bower.json, /can, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /comments, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /copy, /Creators, /CSS, /decrement, /default, /dist, /div, /docs, /docs/examples/jumbotron.html, /Extra, /fonts, /footer, /for, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /height, /hella, /ideal, /img, /in, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /jumbotron, /less, /lg, /LICENSE, /Makefile, /margin, /marketing, /navbar,, /nuget, /of, /on, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /reduce, /responsive, /s, /set, /slideEvent, /sm, /so, /some, /src, /temp.sh, /temp.txt, /then, /Those, /Timeout,, /to, /top, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /views, /we, /wiki, /Wrap, /xs, /_config.yml:  Refactor jumbotron example: == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: b02a0fe768e3703fe889953d9e9d26dae25bc074

[2016-12-18 15:31:25] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/navbar.less:  Button up navbar form which was adding 2px padding to .navbar


[comment]: e69912c163e64af91bdda623dce9cf84b7081eea

[2016-12-18 15:31:46] Gil Barbara made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/hero.html, /docs/examples/jumbotron.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/counters.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Update line-height and padding for input sizes


[comment]: dd4ce35ddc262f0b70a4851009317f153fbf6057

[2016-12-18 15:32:01] Mark Otto made changes to /docs/getting-started.html, /docs/templates/pages/getting-started.mustache:  add meta tag to second example


[comment]: 2428904b4b2c293525b3a13bbe88ac60d9c7d5c2

[2016-12-18 15:32:48] Francisco arenas made changes to /docs/templates/pages/getting-started.mustache, /less/mixins.less:  Update less/mixins.less horizontal three color gradient added


[comment]: 6e96cd1a7c503289bd7dfd41fccaa7eefcc5c91e

[2016-12-18 15:53:10] Vickash Mahabir made changes to /docs/assets/css/bootstrap.css:  Forgot to add built docs css file


[comment]: b30b8c2c1234686b330e86fe24d11894b5d08539

[2016-12-18 15:59:07] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /less/navs.less:  Restore nav tabs, pills, justified variation, disabled links, and a few more things. Still need to add the dropdowns back though.


[comment]: 5c76518f7d4eb5e71ce3e196a1bc98496d3cc80c

[2016-12-18 15:59:17] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/html5shiv.js, /docs/assets/js/respond/respond.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Add respond.js to main docs pages, but only for IE8 and down


[comment]: 7e46b6f6364d754cb87fca35e0897cf2fad09206

[2016-12-18 16:00:07] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /less/grid.less:  Update nav and add bounds for tablet container


[comment]: a8a60e94e329b730a99ce2db50eba96fb83d1f6c

[2016-12-18 16:00:10] Mark Otto made changes to /docs/assets/css/docs.css:  padding twerk


[comment]: 6b193dc22d544d55100c6c0eb237a30b8eaf184b

[2016-12-18 16:00:15] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /less/navbar.less:  More navbar tweaks, including making fixed navbars work in the docs by adding padding to body


[comment]: 992e0d922ae5c15bf9df2d65cbc6293cf203734f

[2016-12-18 16:00:37] Mark Otto made changes to /-f, /.checkbox-inline, /.checkbox.inline, /.radio-inline, /.radio.inline, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /be, /belonging, /bower.json, /CHANGELOG.md, /changes, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/css.html, /docs/templates/pages/css.mustache, /Extra, /file, /fonts, /form, /forms.less, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /less/bootstrap.less, /less/forms.less, /lg, /LICENSE, /Makefile, /nuget, /or, /out.txt, /out2.txt, /Overhaul, /package.js, /package.json, /README.md, /reflect, /Restore, /s, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /update, /wiki, /xs, /_config.yml:  Re-add and update form styles: == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 81a22e189a8e4a513fed6cb30a84aa30b793e246

[2016-12-18 16:00:47] Mark Otto made changes to /docs/assets/css/docs.css:  add back docs footer


[comment]: b80bf2c138ebf7853ea6fcc27e788bd64ea9b852

[2016-12-18 16:00:59] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  Merge pull request added missing class to doc example


[comment]: 60bb95e611b6a096e5d50263e278b4be92e7468f

[2016-12-18 16:01:01] Yohn made changes to /docs/base-css.html, /docs/components.html, /docs/templates/pages/base-css.mustache:  adding class to example code


[comment]: 1da1994ba4fa40ed868ab289e910ec9a0d177458

[2016-12-18 16:01:03] Quy Ton made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/html5shiv.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Add text alignment classes info to docs


[comment]: 267690eb1bd0192338b07c6d4ed2f5b25d2fc143

[2016-12-18 16:01:17] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/html5shiv.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  docs changes, more type improvements, add grid system basics back


[comment]: c34ef691001626728cf5263421899227aa4d3b5b

[2016-12-18 16:01:29] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/css/old_docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/html5shiv.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add text alignment classes from 3.0


[comment]: 98aeb0acf1bac40236eafc1342e88e3d7fc18e94

[2016-12-18 16:02:46] Yohn made changes to /docs/templates/pages/javascript.mustache:  added container options to docs for popover


[comment]: fdd1daeae113fde24391ca4c58d46c29b3871fd9

[2016-12-18 16:02:47] Yohn made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/fluid.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  added container options to docs for popover


[comment]: c91bf424b0c69da931b674a021f48fe471b1d053

[2016-12-18 16:08:04] Fabien made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/justified-nav.html, /docs/examples/marketing-alternate.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Add glyphicons font path variable


[comment]: ee9cd0180d25928f76bfd9b4457275df6a00a619

[2016-12-18 16:12:18] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer-navbar.html, /sticky-footer.html:  add sticky footer with navbar


[comment]: ccf4c2fbe3e4299c64e6a0d7446ba96100375502

[2016-12-18 16:12:35] Mark Otto made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/justified-nav.html, /docs/examples/marketing-alternate.html, /docs/examples/sticky-footer-navbar.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add sticky footer with navbar


[comment]: 91dd77939b4183fa86973056778ad87950674410

[2016-12-18 16:12:45] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /fluid.html, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /hero.html, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/jumbotron.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/normalize.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  Add text alignment utility classes


[comment]: 3096a377a28627fae8b8fbdd543b7ab140b86929

[2016-12-18 16:15:08] Tunghsiao Liu made changes to /docs/getting-started.html, /docs/templates/pages/getting-started.mustache, /less/mixins.less:  Add transition-duration mixin


[comment]: 12b738bf302699a51721d030465e07f76de72bf9

[2016-12-18 16:15:24] Mark Otto made changes to /docs/css.html, /docs/templates/pages/css.mustache:  Add grid column example to form input sizing


[comment]: d594d6377a7e9cda399c25a450b0d27df704d939

[2016-12-18 16:16:05] Yohn made changes to /js/bootstrap-tooltip.js, /js/tests/unit/bootstrap-tooltip.js:  adding container option to tooltips


[comment]: effba9e55c9598985a6be6acd6711ceb9daf2fb1

[2016-12-18 16:16:17] fat made changes to /js/bootstrap-dropdown.js:  add data-api namespace to dropdown


[comment]: 2c0ed072b07f79eb617f15062f52fa349e95305d

[2016-12-18 16:16:18] fat made changes to /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-dropdown.js:  shifting focus to parent and adding aria menuitem for dropdown


[comment]: 24a36df9f6afa27de0dcc44799c9ab428969d8ca

[2016-12-18 16:16:45] fat made changes to /.gitignore, /.travis.yml, /carousel.html, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/justified-nav.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /justified-nav.html, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  add support for s attr on carousel


[comment]: a55605ca57d3607689d8d6b8d2de1c1026bab405

[2016-12-18 16:17:22] Mark Otto made changes to /docs/assets/img/bootstrap-docs-readme.png:  add readme image


[comment]: ccafc8a01023d66768b34b2597e50d6f7df4ca58

[2016-12-18 16:17:26] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/examples/justified-nav.html, /docs/examples/marketing-alternate.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/bootstrap.less, /less/button-groups.less, /less/carousel.less, /less/dropdowns.less, /less/forms.less, /less/media.less, /less/navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/type.less, /Makefile, /package.json, /README.md:  Explore adding icon to readme


[comment]: 558bc52432840ea1b2f413438427164288f10350

[2016-12-18 16:17:31] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/bootstrap-docs-readme.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/examples/justified-nav.html, /docs/examples/marketing-alternate.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-typeahead.js, /less/bootstrap.less, /less/button-groups.less, /less/carousel.less, /less/dropdowns.less, /less/forms.less, /less/media.less, /less/navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/type.less, /Makefile, /package.json, /README.md:  Add docs readme icon


[comment]: 82a758344d108721091d628e3a650931b29e2058

[2016-12-18 16:17:37] fat made changes to /js/bootstrap-carousel.js, /js/tests/unit/bootstrap-carousel.js:  add direction prop to carousel slide event


[comment]: d6d828154a6fdeea31df1ea5849b1942ae1725f5

[2016-12-18 16:19:41] Mark Otto made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-fluid.png, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-justified-nav.png, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-marketing.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-starter.png, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/marketing-alternate.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Merge pull request add comment regarding caveat of


[comment]: 30f72e69e35d11a07729253c79b5ca34dca5c1d5

[2016-12-18 16:21:16] Chris Rebert made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/fluid.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-tooltip.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add comment regarding caveat of


[comment]: 7f9ff0ba5b679914defd8bdd45bcf930ee201286

[2016-12-18 16:23:19] fat made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/jumbotron.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add js support for carousel indicators


[comment]: ecfa09decb7dff6ad601834c2ad400467a72ba96

[2016-12-18 16:25:50] Jim Webb made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Add, /Alert, /Alignment, /belonging, /bower.json, /CHANGELOG.md, /checkboxes, /clarify, /CNAME, /command_file1.sh, /component.json, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /documentation, /Extra, /fonts, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /ISSUE_TEMPLATE.md, /javascript, /jquery.min.js, /js, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /lg, /LICENSE, /Makefile, /modify, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /s, /scrollspy, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /to, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /usage, /wiki, /xs, /_config.yml:  == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 48759eee941729a2e21a89215123b2e05c0b8549

[2016-12-18 16:26:22] Chris Rebert made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  document fieldset[disabled] styling added in


[comment]: 4c82dd3645ec60277b07a161c779f57dda10037c

[2016-12-18 16:27:10] Mark Otto made changes to /-f, /.addon, /.gitignore, /.input-append, /.input-group, /.input-group-addon, /.input-group-btn, /.input-prepend, /.travis.yml, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /All, /and, /base, /belonging, /bower.json, /but, /button, /buttons, /buttons,, /carousel.html, /CHANGELOG.md, /checkboxes, /class, /CNAME, /command_file1.sh, /compatibility, /component,, /component.json, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /Deprecate, /dist, /docs, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/grid-baseline-20px.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /dropdowns, /dropdowns,, /Extra, /fluid.html, /fonts, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /for, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /hero.html, /img, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/scaffolding.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /lg, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /need, /new,, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /reimplement, /require, /s, /segmented, /signin.html, /single, /slideEvent, /sm, /src, /starter-template.html, /sticky-footer.html, /still, /temp.sh, /temp.txt, /That, /Those, /Timeout,, /to, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /use, /wiki, /with, /Wrap, /xs, /_config.yml:  Refactor input groups == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 2526c3fdbeb67732400b5cd5fce8d64de1eeee1a

[2016-12-18 16:29:22] billy gates made changes to /js/bootstrap-scrollspy.js:  Merge pull request scrollSpy - add parent scrollTop to offset calculation


[comment]: a7eb9c294a575b5471ddec45ae75e1d09f7ace4c

[2016-12-18 16:29:23] fat made changes to /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js:  add noConflict functionality to all bootstrap plugins


[comment]: b3019d7aab877cccf03fda3e6894c0fdaa7330f3

[2016-12-18 16:30:20] Mark Otto made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/example-sites/example-athey-creek.jpg, /docs/assets/img/example-sites/example-breakingnews.jpg, /docs/assets/img/example-sites/example-desk.jpg, /docs/assets/img/example-sites/example-jumpstart-ui.jpg, /docs/assets/img/example-sites/example-karma.jpg, /docs/assets/img/example-sites/example-kippt.jpg, /docs/assets/img/example-sites/example-metrotwit.jpg, /docs/assets/img/example-sites/example-scriptogram.jpg, /docs/assets/img/example-sites/example-soundready.jpg, /docs/assets/img/example-sites/example-twitter-translation-center.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/gallery.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/gallery.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add gallery page, fill with a few screenshots to start


[comment]: eca23e9b0fc6265f570f5b8f8ac063b52ec5e57f

[2016-12-18 16:32:03] Mark Otto made changes to /less/responsive.less:  add source attribution for IE10 fix


[comment]: fbec803b553c0b12a11ace0a48adfd8e4e129a8d

[2016-12-18 16:32:50] Blake Embrey made changes to /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/css.html, /docs/customize.html, /docs/examples/fluid.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/grid.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  Add relative positioning to .modal-body - Fixes


[comment]: 4bfab509df289e34d2e29ddd00a3665563de9b3d

[2016-12-18 16:35:42] Mark Otto made changes to /.gitignore, /.travis.yml, /carousel.html, /component.json, /composer.json, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/ico/favicon.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/holder/holder.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  add holder and replace placehold.it


[comment]: acc037de15665614e61563903dbcdc3e4115eea6

[2016-12-18 16:36:01] Mark Otto made changes to /composer.json, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap.min.js, /docs/assets/js/holder/holder.js, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /less/alerts.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/popovers.less, /less/tests/css-tests.html, /Makefile:  add holder and replace placehold.it


[comment]: ddd154481bc9341668f236ca071c936803e43f7a

[2016-12-18 16:36:04] Zulfiqar Ali made changes to /composer.json, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/alerts.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/popovers.less, /Makefile:  added compiled css file


[comment]: 8df2811d4981f5b3cc9291ac1c8c7fddb41427c6

[2016-12-18 16:37:06] Mark Otto made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /back, /belonging, /bower.json, /Center, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /Decrease, /decrement, /default, /dist, /docs, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /img, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /lg, /LICENSE, /link, /Makefile, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /padding, /README.md, /Remove, /s, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /text, /Those, /Timeout,, /to, /top, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /vertical, /wiki, /xs, /_config.yml:  Simpler footer for docs == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: 4d593618e00b6052a1588fd4fb7312da6b3af194

[2016-12-18 16:37:25] Trent Steel made changes to /component.json, /composer.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/fonts/glyphiconshalflings-regular.eot, /docs/assets/fonts/glyphiconshalflings-regular.otf, /docs/assets/fonts/glyphiconshalflings-regular.svg, /docs/assets/fonts/glyphiconshalflings-regular.ttf, /docs/assets/fonts/glyphiconshalflings-regular.woff, /docs/assets/ico/favicon.png, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/less-logo-large.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fonts/glyphiconshalflings-regular.eot, /fonts/glyphiconshalflings-regular.otf, /fonts/glyphiconshalflings-regular.svg, /fonts/glyphiconshalflings-regular.ttf, /fonts/glyphiconshalflings-regular.woff, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/grid.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile, /package.json, /README.md:  add composer.json


[comment]: cea2a701f04a418b6a4627c5215b0c268a213917

[2016-12-18 16:38:15] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/less-logo-large.png, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/glyphicons.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/grid.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile:  adding new fonts and css for glyphicons update


[comment]: 83a3789b5e8ccedc16db3a284c764067e6b25c25

[2016-12-18 16:39:29] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/navs.less:  add justified nav links for tabs and pills


[comment]: 381d967ec84021ebab3db4172435ff2a4c33e409

[2016-12-18 16:39:55] Bradly Feeley made changes to /docs/assets/js/README.md, /docs/base-css.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/javascript.mustache:  Change example email addresses to use RFC 2606 reserved example domain.


[comment]: f1136228a789c6c0853771097f6292a478a056aa

[2016-12-18 16:40:30] fat made changes to /CONTRIBUTING.md, /docs/assets/css/bootstrap.css, /docs/customize.html, /docs/templates/pages/customize.mustache, /less/modals.less:  add note about js style


[comment]: bf10a43ed91abc41fb6062811a2b1c4ed73c5094

[2016-12-18 16:40:31] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/modals.less:  derp, add that in the right spot


[comment]: 9352fe175044f85df6a60dfd1877735cb6c543d5

[2016-12-18 16:40:34] Mark Otto made changes to /.issue-guidelines.js, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /component.json, /docs/assets/css/bootstrap.css, /docs/customize.html, /docs/templates/pages/customize.mustache, /Makefile, /README.md:  add a ton of the new vars to the customizer


[comment]: 92e7f166e7b65259cffcf20a27984bc365dd8b48

[2016-12-18 16:40:39] fat made changes to /.issue-guidelines.js, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /component.json, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/customize.html, /docs/index.html, /docs/templates/pages/customize.mustache, /docs/templates/pages/index.mustache, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /less/bootstrap.less, /less/responsive.less, /Makefile, /README.md:  remove haunt, remove bootstrap dir, add bower support


[comment]: 81c3c1c68cf7cb8a76f9766b1acc55868e647954

[2016-12-18 16:40:43] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/customize.html, /docs/templates/pages/customize.mustache:  add media.less to customizer page


[comment]: ac6625de5fb01067e6f64996c84e93ade654d7d5

[2016-12-18 16:41:18] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-carousel.js, /js/bootstrap-modal.js, /js/bootstrap-tooltip.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-tooltip.js:  add updater function and rebuild


[comment]: 8db7111a63f1fe999555b5c798893b8e0c10aade

[2016-12-18 16:41:45] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /carousel.html, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  add in latest carousel example, reorg examples on getting started


[comment]: bf7833353145966f1934a2da4aa3771cb2436b48

[2016-12-18 16:42:03] Mark Otto made changes to /docs/assets/img/examples/bootstrap-example-carousel.png, /docs/examples/carousel.html, /docs/getting-started.html, /docs/templates/pages/getting-started.mustache:  add in latest carousel example, reorg examples on getting started


[comment]: fa778792c5a00577cc2f59f70499b60bda2a8457

[2016-12-18 16:43:05] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /carousel.html, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/examples/browser-icon-chrome.png, /docs/assets/img/examples/browser-icon-firefox.png, /docs/assets/img/examples/browser-icon-safari.png, /docs/assets/img/examples/slide-01.jpg, /docs/assets/img/examples/slide-02.jpg, /docs/assets/img/examples/slide-03.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  compress images and add new carousel example for .net magazine article


[comment]: e83a974afeca1c5a0f8283344a6068ef444f098f

[2016-12-18 16:43:23] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /carousel.html, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  compress images and add new carousel example for .net magazine article


[comment]: 01a7f175795248629bb3edd4cdb38226338c9b29

[2016-12-18 16:44:37] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-alternate.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-alternate.html, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  adding another template for same-width nav links using


[comment]: ec8394cb6e07be7f20e53a4595f5e59974bf8bc3

[2016-12-18 16:44:56] Mark Otto made changes to /docs/examples/marketing-alternate.html:  adding another template for same-width nav links using


[comment]: b892a373208fd17eb7b0123147715d3bf0a5b2ca

[2016-12-18 16:45:20] frntz made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-tooltip.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/grid.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile:  Update js/bootstrap-tooltip.js Avoid loosing events attached on Jquery object if added via function in popover content


[comment]: 46764a71650f751820c0968bd33458f03dac0387

[2016-12-18 16:45:54] amid2887 made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/grid.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /Makefile:  Add missing icon class definition for navs.less add missing icon class definition for navs: P.S. Sorry for 2 pull requests with the same problem..


[comment]: 8da78223ffe7922f46167e7429c40339e7bc53d2

[2016-12-18 16:45:58] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/buttons.less, /less/forms.less, /less/mixins.less, /less/variables.less:  reset input and button heights with updated padding


[comment]: 0cd186183c5e18f0517d6037d53f29c56adbac72

[2016-12-18 16:46:16] Mark Otto made changes to /less/mixins.less:  add comment for filter opacity browser requirements


[comment]: d49dd766c87ce97dc45f37f3198841ca4e02d9e6

[2016-12-18 16:46:30] amid2887 made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  Add missing icon class definition for buttons.less add missing icon class definition for buttons:


[comment]: cfc032fd4163bd0d2f33686ec942078979c2f11d

[2016-12-18 16:46:45] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /bootstrap/css/bootstrap.css, /bootstrap/css/bootstrap.min.css, /CONTRIBUTING.md, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-marketing-narrow.png, /docs/assets/img/examples/bootstrap-example-signin.png, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/examples/sticky-footer.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/media.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/buttons.html, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms-responsive.html, /less/tests/forms.html, /less/tests/navbar-fixed-top.html, /less/tests/navbar-static-top.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html, /sticky-footer.html:  add sticky footer example per martin bean


[comment]: a4a6244eb7a7514ad7410403bf5b60d1bf3e88b0

[2016-12-18 16:47:01] Mark Otto made changes to /docs/assets/img/examples/bootstrap-example-sticky-footer.png, /docs/base-css.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/sticky-footer.html, /docs/getting-started.html, /docs/index.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /js/bootstrap-tab.js:  add sticky footer example per martin bean


[comment]: f8efc75a66590abb2b788b0d237fb91ba345d6a5

[2016-12-18 16:47:43] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /less/variables.less:  increase padding on navbar links, remove font-size override on .navbar from docs css


[comment]: a419e70a42f7f4c8165e640774082d3fec61b4c4

[2016-12-18 16:48:18] Mark Otto made changes to /CONTRIBUTING.md, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/jquery.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js:  add specific line items to contributing doc for issues, update branch list


[comment]: a6206c98d5dbf21b790638741c88f09a8fc25596

[2016-12-18 16:48:29] Mark Otto made changes to /docs/assets/css/docs.css:  increase padding on homepage button


[comment]: 2a20761f072be4f1c7521c9a6ea38b06db3aeef1

[2016-12-18 16:48:36] Chris Aniszczyk made changes to /CONTRIBUTING.md:  Add CONTRIBUTING.md Signed-off-by: Chris Aniszczyk


[comment]: 783f4885ab984acecfcb2a2986158aaa8933ea2d

[2016-12-18 16:48:40] Mark Otto made changes to /docs/customize.html, /docs/templates/pages/customize.mustache:  add the media css to customizer


[comment]: 78570890659e26f60effee3324fc3255cf6f64a3

[2016-12-18 16:50:33] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /carousel.html, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-narrow.html, /docs/examples/signin.html, /docs/examples/starter-template.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html:  tweak copy on each template, add sign in template


[comment]: 7ea4783df824c84df686edebbd4af34c72503c08

[2016-12-18 16:50:48] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /carousel.html, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-narrow.html, /docs/examples/starter-template.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /signin.html, /starter-template.html:  tweak copy on each template, add sign in template


[comment]: 0bcbcf69ecdbbfb6e200f217f325ac52c6e4e380

[2016-12-18 16:51:03] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /carousel.html, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/carousel.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/marketing-narrow.html, /docs/examples/starter-template.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /starter-template.html:  adding new examples


[comment]: 8d97ae98d24e8f57a0c9cbbd4fcb506ceae057e0

[2016-12-18 16:51:19] Mark Otto made changes to /.gitignore, /.issue-guidelines.js, /.travis.yml, /carousel.html, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/bs-docs-bootstrap-features.png, /docs/assets/img/bs-docs-masthead-pattern.png, /docs/assets/img/bs-docs-responsive-illustrations.png, /docs/assets/img/bs-docs-twitter-github.png, /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/gathercontent.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/grid-baseline-20px.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/customize.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/customize.mustache, /docs/templates/pages/extend.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-affix.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /marketing-narrow.html, /package.json, /README.md, /starter-template.html:  adding new examples


[comment]: e4e2e37c5c713944df61dd807bedb2febca31c13

[2016-12-18 16:51:34] Mark Otto made changes to /docs/assets/img/example-sites/8020select.png, /docs/assets/img/example-sites/adoptahydrant.png, /docs/assets/img/example-sites/breakingnews.png, /docs/assets/img/example-sites/gathercontent.png, /docs/index.html, /docs/templates/pages/index.mustache:  add in some more examples


[comment]: 65d322958ca9b4217548807c54414606182666fb

[2016-12-18 16:51:47] Mark Otto made changes to /less/mixins.less:  add space


[comment]: b53da4b6e7744f2cb44a1cc323fa92ef6b52840d

[2016-12-18 16:52:03] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/forms.less, /less/tests/grid.html:  commenting out stuff and adding grid test page


[comment]: f25129361be813af4c399da8e3041a43ccd2a943

[2016-12-18 16:53:06] Mark Otto made changes to /less/mixins.less:  add comment to go with updated box-shadow mixin


[comment]: ec6b3200035a08c662490ea2696094c47caa2e60

[2016-12-18 16:54:53] Tunghsiao Liu made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-affix.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/bootstrap.min.tmp.js, /docs/base-css.html, /docs/components.html, /docs/components/alert.html, /docs/components/breadcrumb.html, /docs/components/button-group.html, /docs/components/button.html, /docs/components/dropdown.html, /docs/components/form.html, /docs/components/icon.html, /docs/components/modal.html, /docs/components/nav.html, /docs/components/pagination.html, /docs/components/popover.html, /docs/components/progress-bar.html, /docs/components/table.html, /docs/components/tooltip.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/getting-started.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-affix.js, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-tooltip.js, /less/bootstrap.less, /less/buttons.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/pager.less, /less/responsive-navbar.less, /less/responsive.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.html, /less/variables.less, /package.json, /README.md:  Add .transition-delay mixin


[comment]: a9764c34a7ece4213d50a8e0714ebd001daac529

[2016-12-18 16:55:16] Andreas Cederström made changes to /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/forms.less:  Add info state to form validation


[comment]: 361889def92af209c8d3315c4d1152fb9fc4bc36

[2016-12-18 16:55:17] Andreas Cederström made changes to /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/tables.less:  Add .warning to table rows


[comment]: 6dc13573bf31f7bdfa954b3feb027cb2bd38eb13

[2016-12-18 16:55:41] Mark Otto made changes to /less/forms.less, /less/tests/css-tests.html:  add css tests and stuff for


[comment]: 320b75de63f347027774ba7353eea7f6937ab14b

[2016-12-18 16:55:58] Jacob Thornton made changes to /docs/assets/js/bootstrap.min.tmp.js, /Makefile:  add affix to zip


[comment]: 471d913ab61d9e91802606a234f423d08b63567a

[2016-12-18 16:56:01] Mark Otto made changes to /docs/assets/css/docs.css:  add bottom margin back to sidenav for narrow tablets


[comment]: 01572f00bb5671aaab1763b85c9608c10362aef4

[2016-12-18 16:56:06] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/button-groups.less:  ie7 button group and button toggle padding changes


[comment]: 78cb09b440c8a49d988aecaf2adfec042c43351d

[2016-12-18 16:56:09] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /less/responsive-767px-max.less:  run make and add comment


[comment]: 4e979f084d0a0942cb820ca54786ad2b99e4acff

[2016-12-18 16:56:21] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/customize.html, /docs/extend.html, /docs/getting-started.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/javascript.mustache, /less/mixins.less, /less/navbar.less, /less/scaffolding.less, /less/utilities.less:  fix static navbar container issues, clean up docs presentation by unfixing the top navbar in favor of static one, start adding table of contents for longer sections of docs


[comment]: 45dddc59a19f3e9decaa4bf0e0db3f884a0f6ff7

[2016-12-18 16:56:37] Jacob Thornton made changes to /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js, /js/tests/unit/bootstrap-popover.js:  add click option for tooltip, popover - make click default for popover


[comment]: 937cfa6a88919eaa6bfd3e65405093f9bd46c95d

[2016-12-18 16:56:39] Jacob Thornton made changes to /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add note about .nav


[comment]: 2327d30ef5bcbebd5519488178534f2b09de89af

[2016-12-18 16:56:52] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add code snippet to Icon examples =


[comment]: 8b763286df34d4eadd8e5a254b7390a6c1ccbc3e

[2016-12-18 16:56:53] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add code snippet to Icon examples =


[comment]: d71efb855bda3ecd0b0fd079d2d9cb231c8ba71b

[2016-12-18 16:56:53] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Separate Buttons examples in Icon examples section and add code snippets


[comment]: f4f6783cc0a4cf17d7c8344204e4d9a64982a831

[2016-12-18 16:57:03] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add


[comment]: 263ed4e2398e1c9416525f04f3bf52ff0c40bd5a

[2016-12-18 16:57:04] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add span5 from example into multiple grid inputs code snippet


[comment]: f37d4b0918bbcdd507c31f81d00621d03acf0248

[2016-12-18 16:57:05] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add missing placeholders and


[comment]: 25f8ef32605a259648e2085102689bc797c9aa42

[2016-12-18 16:57:08] Erik van der Kolk made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  Add multiple=multiple to Forms =


[comment]: b353565d4e0bf7d6a05b3295c0d8db5ca745bd1c

[2016-12-18 16:57:17] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/scaffolding.html, /docs/templates/pages/scaffolding.mustache:  add docs for fluid offsetting


[comment]: 9df832b4bb81d80fd02b4fe6cc9ea826b0b0454e

[2016-12-18 16:57:49] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/less.html, /docs/templates/pages/less.mustache, /less/dropdowns.less, /less/variables.less:  add separate vars for dropdown link hover and active states


[comment]: 40298ddbf1c26e2c9b7f67a39eeb35734417cc7e

[2016-12-18 16:57:50] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  add note to components about nav list nesting


[comment]: b54264cde0b1e72fbb463e4aa272ed1c2876bd02

[2016-12-18 16:57:52] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/button-groups.less:  add basic vertical button group support


[comment]: 47e06470866b95cc9c5a2885754a169afd74de39

[2016-12-18 16:58:01] Jon Stevens made changes to /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tooltip.js:  add unit tests for destroy behavior of popover and tooltip


[comment]: c7ffe6edc894b00db16bc4386f421a3d8efadd50

[2016-12-18 16:58:17] Purwandi made changes to /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  Add space on navbar button


[comment]: f453909f390f88664cc590fe3f1fa3c0df041200

[2016-12-18 16:58:18] Mark Otto made changes to /docs/assets/css/docs.css, /docs/components.html, /docs/javascript.html, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache:  add a dropdowns section to Components


[comment]: bd19b42c15108b3c60407924a1725473660120d9

[2016-12-18 16:58:24] Marcus Schwab made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /less/alerts.less, /less/mixins.less:  Proper spacing between offsets row-fluids don throwing everything off. So added a different rule for first-child and subsequent spans.


[comment]: 2ecbd36cbf0cb8b2e894b2e36400e59a1c88eb1c

[2016-12-18 16:59:10] Mark Otto made changes to /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html:  add back left rail nav, tweak colors


[comment]: 094e65eb9dd68a4076d5978025b65c7f03792287

[2016-12-18 16:59:21] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/grid-20px.png:  adding 20px grid, setting that on docs


[comment]: 632c6d22a27e5c78f22faae96a1dbd6cab51a9ab

[2016-12-18 16:59:32] Mark Otto made changes to /docs/assets/css/docs.css:  add bs-docs-examples styles from other branch


[comment]: 348668ec13c534160e4560325a3b01e101cec704

[2016-12-18 16:59:37] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  add misc helper classes to components css docs


[comment]: b79c1009678258d96692b916eb4ad432c48ed73d

[2016-12-18 16:59:38] Mark Otto made changes to /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add placeholder to input-prepend to confirm FF placeholder looks good


[comment]: 82ea5847a7188b2798c5dbb0792e53ee8f60db55

[2016-12-18 16:59:56] Jacob Thornton made changes to /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-modal.js:  adds remote source to modal. Remote source can be specified in href or by providing a remote option


[comment]: 354f99f0bd8e1c2dcf9e094245b71e2587bd78c1

[2016-12-18 17:00:16] Jacob Thornton made changes to /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /js/bootstrap-scrollspy.js:  add length to parent dropdown check


[comment]: b8a8927b0cd85ab3873bb0e2841a9f77591d5b5f

[2016-12-18 17:00:17] Jacob Thornton made changes to /README.md:  add link to phantomjs in docs


[comment]: 806a82ef8326e9a7b9b21fce91b827f478298519

[2016-12-18 17:00:21] Jacob Thornton made changes to /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /js/bootstrap-carousel.js, /js/tests/unit/bootstrap-carousel.js:  add relatedTarget to carousel slide event


[comment]: f836473129819c2e348f821ed268451b9b8bf2e4

[2016-12-18 17:00:23] Jacob Thornton made changes to /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js:  add html option back to tooltip and popover to explicitly prevent XSS


[comment]: 5b401a8c16bf54aad4df38790d20f05bfea03822

[2016-12-18 17:00:25] Jacob Thornton made changes to /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /js/bootstrap-collapse.js, /js/tests/unit/bootstrap-collapse.js:  add collapsed class to collapse invoker when it


[comment]: 7875e4833cb7d00db2967078fd6f51adbfd4a351

[2016-12-18 17:00:34] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/forms.less, /less/responsive-767px-max.less, /less/tests/css-tests.html:  fix broken css tests, add fluid input-prepend/-append to tests, fix input-prepend/append for responsive for both fluid and fixed sizing


[comment]: a85c8fe74e2bea9c99ad405dd667035b5307e31e

[2016-12-18 17:00:41] Jacob Thornton made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /js/README.md, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/reset.less, /less/responsive-767px-max.less, /less/responsive-navbar.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/tests/forms.html, /less/tests/navbar.html, /less/type.less, /less/variables.less, /README.md:  add note about contributing


[comment]: 8a06339501587f9ecc62f6a831162cf40e8a0c70

[2016-12-18 17:00:45] Corey Innis made changes to /docs/assets/css/bootstrap.css, /less/mixins.less, /less/navbar.less:  fixes .placeholder to work as a grouped selector adding the the result can be seen in the generated bootstrap.css, which include the -ms vendor extension.


[comment]: 287086758be44fd35db83ffd763966b866381ce9

[2016-12-18 17:00:46] Mark Otto made changes to /docs/download.html, /docs/index.html, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache:  add tracking but for production only


[comment]: cc8b260ed8730f7e971e2c50fc01cdd0169cdddd

[2016-12-18 17:00:47] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  adding google analytics tracking to docs


[comment]: 7fa9f605d624fd1cc28ec610b3763714d3865a6b

[2016-12-18 17:00:58] Mark Otto made changes to /docs/assets/css/bootstrap.css:  recompile after adding ms-placeholder


[comment]: 10c6db4b14e5eb26bd663996233e3ac3075d5cb4

[2016-12-18 17:01:23] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-modal.js:  add proper role to dialog markup and cleanup modal logging


[comment]: a25e78f9c95d389a141c4dd7cee70f267fc75da2

[2016-12-18 17:02:59] Mark Otto made changes to /.gitignore, /.travis.yml, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/forms.html, /docs/examples/hero.html, /docs/examples/navbar.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /forms.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar.html, /package.json, /README.md, /starter-template.html:  add forms test page for all html5 input types and refactor selectors


[comment]: a0809ceebe5332a1c3e355a762d1bff3e477ce37

[2016-12-18 17:03:16] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/examples/forms.html, /less/forms.less:  add forms test page for all html5 input types and refactor selectors


[comment]: d03abac6281ac7c63080e6ab96de8bdb746bbf1e

[2016-12-18 17:03:34] Mark Otto made changes to /.gitignore, /.travis.yml, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/navbar.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/phantom.js, /js/tests/server.js, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-phantom.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /navbar.html, /package.json, /README.md, /starter-template.html:  adding navbar example, for fixed and static navbars


[comment]: 1b537c6f9c86806143c6e7afb3f720c99da7006c

[2016-12-18 17:03:49] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/examples/navbar.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-tooltip.js, /js/README.md, /less/dropdowns.less, /less/forms.less, /less/mixins.less, /less/responsive-767px-max.less, /less/responsive-navbar.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/type.less, /less/variables.less:  adding navbar example, for fixed and static navbars


[comment]: ca369c4b2af2a94acea00cd228d87a30fe5d2886

[2016-12-18 17:04:36] Synchro made changes to /less/mixins.less:  Add Opera prefix


[comment]: 5ffb6d670683a32ec2a31c8550ea2669bfac7559

[2016-12-18 17:04:38] Synchro made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-scrollspy.js, /js/bootstrap-typeahead.js, /js/README.md, /less/mixins.less, /less/navbar.less, /less/responsive-767px-max.less, /less/tests/css-tests.css, /less/tests/css-tests.html:  Add .hyphens mixin


[comment]: 5be84ad0b7156edcd53d4c1ef81ad0f8cf0cbe4b

[2016-12-18 17:05:29] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/close.less, /less/responsive-1200px-min.less, /less/responsive-768px-979px.less, /less/thumbnails.less:  restore margins on thumbnails, add comments about it


[comment]: c99dcd2e93a045701278d924470e10a4a180bc39

[2016-12-18 17:06:11] Chris Aniszczyk made changes to /.gitignore, /.travis.yml, /package.json, /README.md:  Add Travis CI Support Continous integration is nice, fixes Signed-off-by: Chris Aniszczyk


[comment]: c09602d172059c9fac67639ee803c6652dcc2c29

[2016-12-18 17:06:25] Han Lin Yap made changes to /less/mixins.less:  add -ms-user-select


[comment]: 6506ede6323ee60d4d7f8171937d92141a64e09e

[2016-12-18 17:06:52] Jacob Thornton made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/bootstrap.js, /docs/assets/js/bootstrap.min.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /less/badges.less, /less/bootstrap.less, /less/button-groups.less, /less/buttons.less, /less/close.less, /less/dropdowns.less, /less/forms.less, /less/labels-badges.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/sprites.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/thumbnails.less, /less/type.less, /less/variables.less, /Makefile, /README.md:  add bootstrap + bootstrap.min.js to gh-pages for @remy


[comment]: e985681758c3fef534f5bbe86c12b884a8333cbe

[2016-12-18 17:07:03] Jacob Thornton made changes to /.gitignore, /Makefile:  add zip to git ignore, and fix gh-pages make


[comment]: b14455b03a977cbbf99112d39b55461785666a3f

[2016-12-18 17:07:13] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/examples/fluid.html, /js/bootstrap-tooltip.js, /js/tests/unit/bootstrap-tooltip.js, /less/navbar.less, /less/navs.less, /less/responsive-navbar.less:  add tests for mouseout delay in tooltip


[comment]: dbde2dc9e40f077af4fcaa1714ade7bc94398da9

[2016-12-18 17:08:03] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/.jshintrc, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /less/sprites.less, /Makefile, /README.md:  adding icon classes to finish off glyphicons 1.6 update


[comment]: 575f18aaf49abb0289185f6409bee031947ccf69

[2016-12-18 17:08:15] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /js/.jshintrc, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-transition.js, /Makefile, /README.md:  add jshint support + a few minor stylistic changes


[comment]: 0e6f12af861745961a90aef58d8d783bebd0b58e

[2016-12-18 17:08:21] ctalkington made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/img/example-sites/kippt.png, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples/fluid.html, /docs/javascript.html, /docs/less.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/unit/bootstrap-tooltip.js, /less/button-groups.less, /less/forms.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/responsive-767px-max.less, /less/responsive-navbar.less, /less/variables.less, /Makefile:  add


[comment]: 3ecf1098357618092280b2e7c562a1ef5bf11959

[2016-12-18 17:08:39] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  fix conflicts, add docs example for two buttons on an append


[comment]: 0a71f171bc63dcfea42fe002bab00454d728fc42

[2016-12-18 17:08:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/less.html, /docs/templates/pages/download.mustache, /docs/templates/pages/less.mustache, /less/forms.less, /less/variables.less:  readd bootstrap.zip, add @inputBorderRadius var to close


[comment]: 4b81c0dff371edad2afd5df77c957265235e34b1

[2016-12-18 17:08:49] Bryan Petty made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-typeahead.js, /less/badges.less, /less/bootstrap.less, /less/button-groups.less, /less/buttons.less, /less/close.less, /less/dropdowns.less, /less/forms.less, /less/labels-badges.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/thumbnails.less, /less/type.less, /less/variables.less, /README.md:  Changed .nav-collapse to clear both instead of left, and added compiled files.


[comment]: 83febb3452ecd81241ddc004509ec64de8b13a92

[2016-12-18 17:09:05] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-tooltip.js, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js:  remake and add isHTML check to popover as well


[comment]: 4bd611884a5f1dd02878f73bccd51d85c1e49186

[2016-12-18 17:09:06] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-typeahead.js, /less/badges.less, /less/bootstrap.less, /less/button-groups.less, /less/buttons.less, /less/close.less, /less/dropdowns.less, /less/forms.less, /less/labels-badges.less, /less/labels.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/tables.less, /less/tests/css-tests.css, /less/tests/css-tests.html, /less/variables.less, /README.md:  detect if title in tooltip is text or html. if text - use all add a few notes to js readme about updated event


[comment]: cffadd8c71be0c7595801623d39e5f545d0f4028

[2016-12-18 17:11:07] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/dropdowns.less:  add position relative to .dropup


[comment]: ea437351ed115b240e9b150da7ee93582f31dd17

[2016-12-18 17:11:11] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add heads up note for required href on alert dismiss actions


[comment]: 4893928310288d7bccb400017d333c6a49700046

[2016-12-18 17:11:12] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add back href for alerts in components docs to make close work on iphone


[comment]: 825227474b57c90181e9c1b43da952d01b6c1dc1

[2016-12-18 17:11:13] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add refresh method documentation to js docs to close


[comment]: 3e2e111b17ff875a84773e00bd0b34ff8bf6bc3a

[2016-12-18 17:11:15] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/css-tests.html, /docs/templates/pages/css-tests.mustache:  add css tests for fluid rows and inputs


[comment]: 998c8a6e3d3962152c1ebfe6cd0431b87ae3fb62

[2016-12-18 17:11:16] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/mixins.less, /less/responsive-767px-max.less:  fix double padding issue on fluid layout and example


[comment]: d0526e31fa291bd1ef943081ff7248e734edccb7

[2016-12-18 17:11:21] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  remove padding on .search-query for IE7-8 since it doesn


[comment]: b81a082cd13759bd5f0ff2a90513a56d59ace313

[2016-12-18 17:11:26] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css-tests.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css-tests.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  add navbarheight support to .brand and .nav links in navbar


[comment]: a7b8e52f8e08cc821d7324153885c085fad25c1a

[2016-12-18 17:12:01] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css-tests.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css-tests.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utilities.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  Overhaul the responsive utility classes: 1. Rename file from responsive-utility-classes.less to responsive-utilities.less 2. Add additional help text around the documentation for the classes in Scaffolding 3. Remove unnecessary display values on initial classes 4. Drop block values for inherit for better support on inline and table elements 5. Make use of !important on every class to avoid classes with more specific selectors


[comment]: 582f4789ead572d0b7924556268a3e8248279350

[2016-12-18 17:12:18] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/apple-touch-icon-114-precomposed.png, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-57-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/soundready.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/css-tests.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/css-tests.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels-badges.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utility-classes.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  adding 144x144 ipad touch icon


[comment]: d1864b3608d215ee22daf96268f878b1818c6de1

[2016-12-18 17:12:33] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/ico/apple-touch-icon-144-precomposed.png, /docs/assets/ico/apple-touch-icon-72-precomposed.png, /docs/base-css.html, /docs/components.html, /docs/css-tests.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  adding 144x144 ipad touch icon


[comment]: 3e7920820a4c8b93282628ade9281ff0d4484a45

[2016-12-18 17:12:38] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-transition.js, /js/bootstrap-transition.js:  add missing closing brace


[comment]: 0dfff052cb27efdb81883449112adf6e0960aea4

[2016-12-18 17:12:39] Jacob Thornton made changes to /js/bootstrap-transition.js:  add MSTransitionEnd event to js plugin


[comment]: 6dc59a9c3e0facab3abed7cb66d90c2316530014

[2016-12-18 17:12:43] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add explict note that tooltip delay isn


[comment]: bccc2cb7191eb54a4d67563625a748d7ecd381d4

[2016-12-18 17:12:45] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /js/bootstrap-alert.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-carousel.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-tab.js:  add preventDefault support for all inital event types


[comment]: de7aee246591f0be9ee58079175b42af7f5a6947

[2016-12-18 17:13:19] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/css-tests.html, /docs/templates/pages/css-tests.mustache, /less/tables.less:  fix broken tables with double borders and such, add css tests page to start with table edge cases


[comment]: 622b8fa3f0d54e1c356fbe76d7bdc407919ff840

[2016-12-18 17:13:20] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/index.html, /docs/templates/pages/index.mustache:  adding blog link to docs homepage


[comment]: e84161076b6c54be4ab0950f5d91c23456a967a7

[2016-12-18 17:13:22] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add mention of transitions plugin requirement on collapse


[comment]: f330de0b5c506267dcee917c23844697ee56230d

[2016-12-18 17:13:23] Mark Otto made changes to /less/forms.less:  add comment for append/prepend z-indexing


[comment]: 7ea34ae0ef79c793e9a9d393b4eef825b71e84b5

[2016-12-18 17:13:30] TJ Rana made changes to /README.md:  Add the on lines 28 and 29


[comment]: 7376eef378fe7d5e69b8b8cce93c7c64b751d55a

[2016-12-18 17:13:31] TJ Rana made changes to /README.md:  Add s to bumps on line 30


[comment]: 20da2c8ea08da9d15b72844f54bb91c9cba8b28e

[2016-12-18 17:13:35] Mark Otto made changes to /less/responsive-1200px-min.less, /less/responsive-767px-max.less, /less/responsive-768px-979px.less, /less/responsive-navbar.less, /less/responsive-utility-classes.less:  add the broken out responsive files


[comment]: dbadac183df8efff4307b2c28daac8414165feaa

[2016-12-18 17:13:38] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/templates/pages/download.mustache:  add new @formActionsBackground to customize page


[comment]: 1852d077bfa15308808c470a031f6e6b5c3dc8d2

[2016-12-18 17:13:39] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/css-tests.html, /docs/less.html, /docs/templates/pages/css-tests.mustache, /docs/templates/pages/less.mustache, /less/forms.less, /less/tables.less, /less/variables.less:  add shell of tests page, lighten form actions background and give it a variable


[comment]: b011daf67fbb3cde6c33b40a0347d7e1a8d183ad

[2016-12-18 17:13:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/less.html, /docs/templates/pages/less.mustache:  finish adding remaining component variables to less docs page


[comment]: d7af2714c66ce19ba63e0871837f35dac73ecf66

[2016-12-18 17:13:58] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /less/badges.less, /less/bootstrap.less, /less/labels-badges.less, /less/labels.less, /README.md:  remove separate badges and labels, add single file instead, remove hover from non-link badges/labels


[comment]: cfce34e3000b2c02549e3af280668afea61fa752

[2016-12-18 17:14:01] Marcus Bointon made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/components.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /README.md:  Add more examples for activating tabs Make naming of tab id consistent


[comment]: 02a67ea59eb8ee28ba4220898c1a0b2052a80915

[2016-12-18 17:14:16] Marcus Bointon made changes to /docs/javascript.html:  Add note about styling tabs Fix typo in popover docs


[comment]: 07d23b927ee4eefdee51d4fcbffb3dece33be698

[2016-12-18 17:14:25] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-scrollspy.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add activate to scrollspy docs


[comment]: cdd158c57182092a7ced90af06e7dcc0e4e8e29b

[2016-12-18 17:14:36] Mark made changes to /docs/components.html, /docs/templates/pages/components.mustache:  Could have sworn I added that


[comment]: 527fb87dadd1e677f132ca3db0b02825d5bd57e5

[2016-12-18 17:14:39] Jacob Thornton made changes to /docs/download.html, /docs/templates/pages/download.mustache, /js/tests/index.html, /less/mixins.less, /less/variables.less:  add /head


[comment]: 2c4230e2d3abde2bbf3b9d2798d8c9ce2c9f81da

[2016-12-18 17:14:40] ctalkington made changes to /docs/assets/css/bootstrap.css, /docs/download.html, /docs/templates/pages/download.mustache, /less/mixins.less, /less/navbar.less, /less/variables.less:  update docs to match variable addition.


[comment]: 99e96f64f7dbaba8c83d7d69e64247969765b9e8

[2016-12-18 17:14:42] ctalkington made changes to /docs/download.html, /docs/templates/pages/download.mustache:  update docs to match variable addition.


[comment]: e12c66aabead93f3ac015e6a6aee307185bc7667

[2016-12-18 17:15:02] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/templates/pages/download.mustache, /less/navbar.less, /less/variables.less:  adding border variable for dropdowns, making dropdown carets use dropdown vars


[comment]: 685039d608e16fc207ed2d8b5f31d47d6d0e6ae6

[2016-12-18 17:15:35] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  add a super jank fix for horizontal-forms and .input-prepend/append in IE7


[comment]: d36f3d0a59a16350647b5eb39a18adb69e725ba2

[2016-12-18 17:15:39] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/index.html, /docs/templates/pages/index.mustache:  clean up links on docs homepage and add link to direct download with docs


[comment]: ac7f571e536f4a6d5ee28fba50810d84e4dc1403

[2016-12-18 17:15:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/modals.less:  enable button groups in modal-footer by removing 5px added margin between .btn


[comment]: ee5d2ec91aab9ec086b57a21059617355639b32c

[2016-12-18 17:15:52] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/mixins.less, /less/responsive.less:  add block level input mixin for border-box box-sizing


[comment]: 635ee36e11d4e981b06034057e4990e2e63eec2a

[2016-12-18 17:16:21] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/less.html, /docs/templates/pages/components.mustache, /docs/templates/pages/less.mustache, /less/mixins.less, /less/progress-bars.less:  fix gradient mixins by escaping them, add notes on progress bars


[comment]: 5de8b277c6bcc1102e61fa41e1f498617e5fcbf8

[2016-12-18 17:16:24] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/download.html, /docs/templates/pages/download.mustache, /less/navbar.less, /less/variables.less:  add vars for navbar search


[comment]: a3e9fc547cca06da9b0a3449aa447436665b6fb9

[2016-12-18 17:16:26] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/download.html, /docs/templates/pages/download.mustache, /less/navbar.less, /less/variables.less:  clean up search form in navbar, add new variable for placeholder text color


[comment]: 145a36323c209e03c47965f6e341245c63b4e6e2

[2016-12-18 17:16:32] Mark Otto made changes to /docs/assets/img/example-sites/soundready.png:  add new example site thumbnail


[comment]: dd5cffc308f9c990ed40be074c864d0ed563ef12

[2016-12-18 17:16:40] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/button-groups.less, /less/dropdowns.less:  add button sizes to docs for button dropdowns, clean up styles for them


[comment]: c7eb1ab49a585b58f2ef8ec8450a704cb5e0172c

[2016-12-18 17:16:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/mixins.less, /less/navs.less:  make nav padding and negative margins the same


[comment]: 3ff78d138a66eb3af4d4484adffabf4e4031806a

[0000-00-00 00:00:00] Milos Gavrilovic made changes to /less/reset.less, /Makefile:  Add More info: h5bp.com/i/440


[comment]: 1cc1852a9a7911641a30709a6447f3a1386c9919

[2016-12-18 17:17:02] Luke Thomas made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/build/index.js, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/upgrading.html, /js/bootstrap-carousel.js, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-typeahead.js, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/progress-bars.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/type.less, /less/variables.less, /Makefile, /README.md:  added ability to set custom colors for popover arrow mixin


[comment]: bcef12dfcc8d7e0df03437589f22174042745d78

[2016-12-18 17:17:10] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/index.html, /js/bootstrap-typeahead.js, /js/tests/unit/bootstrap-typeahead.js, /Makefile:  add version to min js


[comment]: 6b9f70797d812f5a3a90035e4e8ccc2b7cfd0f66

[2016-12-18 17:17:28] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/type.less, /less/wells.less:  adding well sizes


[comment]: 79090ac12115bb5402a4756e791fb14dd7a1257b

[2016-12-18 17:17:31] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/forms.less, /less/mixins.less:  fix input grid sizing, fix background color on form actions and append add-ons


[comment]: d98a2e92340509fe9835103c799d3433c0c0d961

[2016-12-18 17:17:33] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/tables.less, /less/variables.less:  adding table variables


[comment]: d3e922f0c8dc309bc609ebd75fd7e90134c1eaca

[2016-12-18 17:17:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-tooltip.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-carousel.js, /js/bootstrap-tooltip.js, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pagination.less, /less/progress-bars.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/type.less, /less/variables.less, /README.md:  add a ton new variables for type, buttons, inputs


[comment]: 3cbc40b12995ff1cfa2914e15582991466baa536

[2016-12-18 17:17:50] Tarsis Azevedo made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-tooltip.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-carousel.js, /js/bootstrap-tooltip.js, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/button-groups.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pagination.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/type.less, /README.md:  add uglify-js install information in compiling section. improve issue


[comment]: 7525aac8306b0c69f56e479c9ecf4fa8ff55c712

[2016-12-18 17:19:02] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  make .input-prepend/append .add-on text color the same as labels,


[comment]: 1fbe0bb290e560ebd18d39dc448f0bcebd2ea72a

[2016-12-18 17:19:20] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  really add protocol to examples


[comment]: 7bdd9551edddd379ac999d034aa5c435fbba9bc9

[2016-12-18 17:19:36] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /less/mixins.less:  really add protocol to examples


[comment]: 86159872433e39800374d563dde28afaa29545f0

[2016-12-18 17:19:37] Jacob Thornton made changes to /bootstrap/css/bootstrap.css, /bootstrap/img/glyphicons-halflings-white.png, /bootstrap/img/glyphicons-halflings.png, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/mixins.less:  add guard for child spans


[comment]: 163f58ff8133a892bf1bcf57f5d00d466d441a3d

[2016-12-18 17:19:40] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add heads up label to new docs mention


[comment]: dd94f8d50971e657cd0b2b388965ba82b436354f

[2016-12-18 17:19:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  remove warning from icons section about :after labels, add section to explain spacing


[comment]: 430915305178cc091f1d121ad98a50b93ccf99cd

[2016-12-18 17:19:52] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-carousel.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/index.html, /docs/javascript.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-carousel.js, /less/alerts.less, /less/badges.less, /less/bootstrap.less, /less/button-groups.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pagination.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/type.less, /README.md:  add version to docs homepage, fix docs example for forms


[comment]: 74a3c763b47e146e354624cea56b73fbf514ad97

[2016-12-18 17:20:36] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add note about backdrop static


[comment]: 8609a77bd2f2b18a88efea5b31d6b6f90036e702

[2016-12-18 17:20:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css:  add clearfix to .form-actions for .pull-right and .pull-left supported buttons, per


[comment]: b86969f762c7c1c94e75eebd9905ef568713d647

[2016-12-18 17:20:50] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/mixins.less:  restore fixed navbar container reset to grid mixin, add override for inputs within grid mixins to fix


[comment]: 92a54a7b723065ad6c64520b2a75b410682fc755

[2016-12-18 17:20:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/badges.less, /less/forms.less, /less/grid.less, /less/labels.less, /less/mixins.less, /less/responsive.less:  tighten padding on labels and badges given default line-height


[comment]: b4cc6c74f59442879ba2b1ed3e86d26e62390835

[2016-12-18 17:21:05] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/navbar.less:  add support and docs for .navbar-fixed-bottom


[comment]: 45cec4a6fa0145611dcc9ac4b4d6f56aa759e7e8

[2016-12-18 17:21:14] Emanuele Gaspari made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/scaffolding.html, /docs/templates/pages/scaffolding.mustache, /less/badges.less, /less/forms.less, /less/labels.less, /less/mixins.less, /less/navs.less, /less/responsive.less, /less/scaffolding.less, /less/tables.less:  added .span[13-24] and .offset[12-23] to support up to 24-columns layout


[comment]: f3ad4c7183251713eb021a400211cc9b07577080

[2016-12-18 17:21:21] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-carousel.js, /docs/scaffolding.html, /docs/templates/pages/scaffolding.mustache, /js/bootstrap-carousel.js, /less/forms.less, /less/responsive.less, /less/scaffolding.less:  adding responsive utility classes and matching docs section with super neato table and test


[comment]: 06d4756114f55406b99d20a83eec95039d9af4bd

[2016-12-18 17:21:29] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/download.html, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /less/badges.less, /less/bootstrap.less:  adding basic badges support


[comment]: 7ef7547a1421825cb73382ad6317aba8affe3dc8

[2016-12-18 17:21:43] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/dropdowns.less, /less/mixins.less, /less/navs.less:  add horizontal divider support to nav list, including documentation for it, per


[comment]: ad546c9631075cc411345b9063eee651e82432a5

[2016-12-18 17:22:01] Jacob Rask made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/alerts.less, /less/mixins.less:  Add Opera-prefixed radial gradient Tested and works in Opera 11.61


[comment]: c1775da18714170847e1fb7768f375803b63c489

[2016-12-18 17:22:07] Jacob Rask made changes to /-f, /1573, /2931, /3549, /800px, /887, /==, /a.out, /Alert, /Alignment, /belonging, /bower.json, /CHANGELOG.md, /checkboxes, /CNAME, /command_file1.sh, /composer.json, /CONTRIBUTING.md, /convert.cpp, /convert2.cpp, /Creators, /decrement, /default, /dist, /docs, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /Extra, /fonts, /form, /Gemfile, /Gemfile.lock, /grunt, /Gruntfile.js, /http://en.wikipedia.org/wiki/Abbreviation, /http://en.wikipedia.org/wiki/Initialism, /img, /ISSUE_TEMPLATE.md, /jquery.min.js, /js, /less, /less/type.less, /lg, /LICENSE, /Makefile, /nuget, /out.txt, /out2.txt, /package.js, /package.json, /README.md, /s, /slideEvent, /sm, /src, /temp.sh, /temp.txt, /Those, /Timeout,, /twbs, /U+E033, /U+E044, /U+E046, /U+E104, /U+E109, /U+E123, /U+E136, /U+E139, /U+E142, /U+E146, /undesirably,, /wiki, /xs, /_config.yml:  Add class for upper case abbreviations, aka initialisms Read more: == 1573 2931 3549 800px 887 Alert Alignment a.out belonging bower.json CHANGELOG.md checkboxes CNAME command_file1.sh composer.json _config.yml CONTRIBUTING.md convert2.cpp convert.cpp Creators decrement default dist docs Extra


[comment]: b776cae902cf4cd6c0d7227214b8a835be8df750

[2016-12-18 17:22:41] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/download.html, /docs/templates/pages/download.mustache:  add mention of js compilation to single file in customize page per


[comment]: ec05ebc5ed2c2ecf76f0ff7ae38056a0cc72f375

[2016-12-18 17:22:42] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add small section to navbar docs on text in the component, per


[comment]: 268e7d67abb32ed5cfc575c71f03d635672e781c

[2016-12-18 17:23:01] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/buttons.less:  add mini buttons per


[comment]: 0369c1fcfc22530171fdf6a1d6400767dc13f609

[2016-12-18 17:23:04] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache, /docs/upgrading.html:  add mention of navbar vertical divider in docs


[comment]: c3d3cf7262ff53215f11ec4772c9c787643b33e2

[2016-12-18 17:23:06] Jacob Thornton made changes to /docs/templates/pages/upgrading.mustache:  add note about popover placement


[comment]: b3e4e5ae2212c4bda6424815871499d9c7693ee6

[2016-12-18 17:23:08] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add idea to modal markup exmaple


[comment]: 6e77c9d1233c1621deeaa2dd00e6eca3fd618610

[2016-12-18 17:23:28] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/unit/bootstrap-button.js, /less/breadcrumbs.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/labels.less, /less/mixins.less, /less/navbar.less, /less/navs.less, /less/reset.less, /less/responsive.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/type.less, /less/variables.less, /README.md:  add semicolons to the end of js files


[comment]: 28cfa8be03bad9430d14cc1a5b511ace65cdfa4d

[2016-12-18 17:23:34] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-modal.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /js/bootstrap-button.js, /js/bootstrap-modal.js, /js/README.md, /js/tests/unit/bootstrap-button.js, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/labels.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/reset.less, /less/responsive.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/type.less, /less/variables.less, /README.md:  add irc note


[comment]: 60826077e7384e548c44c26531e7ae94e12fbcf4

[2016-12-18 17:23:40] Andreas Cederström made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/buttons.less, /less/labels.less:  Clean up inverse button using variables, adding button group examples. Also adding inverse inline label


[comment]: 944c7298d345dd46142a8338c59777827bdbde0c

[2016-12-18 17:23:45] Mark Otto made changes to /docs/assets/bootstrap.zip, /less/mixins.less:  adding makeRow and makeColumn mixins for generating more semantic layouts


[comment]: be6fdd9a62a41bf4316dbe4c139787a568ac5bb7

[2016-12-18 17:23:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add docs for alt form control sizing per


[comment]: 4d1f1f0fc7117b9edae1c1b1c0c2c899ffcd72e3

[2016-12-18 17:23:48] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add typography pattern .page-header to components per


[comment]: 16f2e0e19e97b72d061b6c0041caad33cdd34067

[2016-12-18 17:23:51] Mark Otto made changes to /README.md:  add link to docs compiling section in readme


[comment]: ac9ac4ddae7fc9f9c030d8ade789ec65d9a2ec05

[2016-12-18 17:23:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add note to button dropdowns about js plugin dependency per


[comment]: 163c98ea7e321ce3a1b38128cfb2bec6cd76e6de

[2016-12-18 17:23:54] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/modals.less:  clean up modals.less comments, add new class for optional use on modal forms to remove bottom margin


[comment]: 1b32e982ade1fc5275a851b711b45f6a0ed21b0c

[2016-12-18 17:23:58] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add hero-unit docs per


[comment]: a9e469e75aba9edb6e4b0eb29f0a51dbef3167b7

[2016-12-18 17:24:01] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less, /less/navbar.less, /less/variables.less:  add navbar background hover variable and fix uneditable-input with append/prepend controls


[comment]: a72ef967ba7e4870fb1d737dedf8bf8a10ae6587

[2016-12-18 17:24:13] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/javascript.mustache, /docs/upgrading.html:  re-add protocol to the shim


[comment]: ed07a4d0ce0e769ef6efbd8d465670b26a0a5e37

[2016-12-18 17:24:18] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /less/buttons.less, /less/code.less, /less/forms.less, /less/navs.less, /less/responsive.less, /less/sprites.less, /less/tables.less, /less/type.less, /less/variables.less:  add note about popover placement


[comment]: a497e9010a5fcf4fce7e7112a0d3f32da57e8adb

[2016-12-18 17:24:30] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/upgrading.mustache:  make button examples button element and add upgrade note on tooltip positions per


[comment]: 89205d9db43f6c2fb2ed14cdb11c50c858de0550

[2016-12-18 17:24:44] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/type.less, /less/variables.less:  manually address


[comment]: c720d951be4481dab684955b7ef1a4ebb03ed0cf

[2016-12-18 17:24:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add best practices and re-org the button groups


[comment]: 9ba9185afc6a91d8047bb76654af429d7efba96b

[2016-12-18 17:27:54] Torsten Baldes made changes to /less/mixins.less:  Removed double declaration of Skew + added translate3d to mixins.less


[comment]: c8c4d5b3925b033723a3f589db9c579b37ca5ceb

[2016-12-18 17:27:55] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/assets/js/bootstrap-modal.js, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /js/bootstrap-modal.js, /js/tests/unit/bootstrap-alert.js, /less/buttons.less, /less/code.less, /less/dropdowns.less, /less/forms.less, /less/reset.less, /less/sprites.less, /less/variables.less:  fix alert tests + add show option back to modals


[comment]: 85e401a6567e51016357acfe6b01cd5b5c330652

[2016-12-18 17:28:05] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/labels.less:  add label hover style for ability to make it a link


[comment]: 2a192468d311289e9e219cf8cbe3047da4aa3381

[2016-12-18 17:28:18] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/scaffolding.html, /docs/templates/pages/scaffolding.mustache:  address


[comment]: 53da88e561abf4a5802188ff1901e6915b85c18b

[2016-12-18 17:28:22] Mark Otto made changes to /docs/assets/bootstrap.zip, /less/mixins.less:  add mixin for text-overflow


[comment]: f59b7ce8ea0051287488ff2119dc29a066429eaa

[2016-12-18 17:28:23] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add mention of required classes to horizontal forms


[comment]: abf4ecac4dbd378a4985880e27f2897ebca75e7b

[2016-12-18 17:28:24] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add another code example for horizontal forms


[comment]: 83cb1053178241d95b0f53da062a4b742d0313cc

[2016-12-18 17:28:25] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  adding code snippets to form examples


[comment]: 9ab843b936a6bc9889f0f55a83f13cb25a3990bd

[2016-12-18 17:29:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add mention of classes to use for button sizes


[comment]: e92e9f1138d8aa6a7ccc640ce3fb091bbf07acfd

[2016-12-18 17:29:55] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/index.html, /docs/templates/pages/index.mustache:  add count to follow button, tweak links to fit on one line for 940px


[comment]: 1ec6628e8005b17ecf16b194450874d8e988a45d

[2016-12-18 17:30:18] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/templates/pages/base-css.mustache:  add note for icon class usage per


[comment]: 25ffe14c1bf43539d12b459a3807d37d826d1246

[2016-12-18 17:30:19] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html:  add line item to docs on upgrading per


[comment]: cc8a8df125dafb0d90babcef05819e15225f2234

[2016-12-18 17:31:09] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  setting the body padding to fix...


[comment]: d66eb91437bc5394344b36c9f717bfb5e0e206d3

[2016-12-18 17:31:24] ejain made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/ico/favicon.ico, /docs/assets/img/bird.png, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/assets/js/google-code-prettify/prettify.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/examples/fluid.html, /docs/examples/hero.html, /docs/examples/starter-template.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /fluid.html, /hero.html, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /js/bootstrap-alert.js, /js/bootstrap-button.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tooltip.js, /js/bootstrap-transition.js, /js/bootstrap-typeahead.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-alert.js, /js/tests/unit/bootstrap-button.js, /js/tests/unit/bootstrap-collapse.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tab.js, /js/tests/unit/bootstrap-tooltip.js, /js/tests/unit/bootstrap-transition.js, /js/tests/unit/bootstrap-typeahead.js, /js/tests/vendor/jquery.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /less/accordion.less, /less/alerts.less, /less/bootstrap.less, /less/breadcrumbs.less, /less/button-groups.less, /less/buttons.less, /less/carousel.less, /less/close.less, /less/code.less, /less/component-animations.less, /less/dropdowns.less, /less/forms.less, /less/grid.less, /less/hero-unit.less, /less/labels.less, /less/layouts.less, /less/mixins.less, /less/modals.less, /less/navbar.less, /less/navs.less, /less/pager.less, /less/pagination.less, /less/popovers.less, /less/progress-bars.less, /less/reset.less, /less/responsive.less, /less/scaffolding.less, /less/sprites.less, /less/tables.less, /less/thumbnails.less, /less/tooltip.less, /less/type.less, /less/utilities.less, /less/variables.less, /less/wells.less, /LICENSE, /Makefile, /README.md, /starter-template.html:  setting the body padding to fix the issue described in


[comment]: 1b8863f925e3c4161259b4d2aafe132abe9ca49f

[2016-12-18 17:31:41] ejain made changes to /docs/examples/starter-template.html, /js/tests/unit/bootstrap-button.js:  setting the body padding to fix the issue described in


[comment]: 5c1527abc560d38e695eb8d643953a83fb37da7a

[2016-12-18 19:24:44] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/templates/pages/download.mustache, /less/patterns.less, /less/print.less:  remove unused css files and add scaffolding and hero-unit to the builder


[comment]: 59016d2198d18904a02f122601dc828663c506b6

[2016-12-18 19:24:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/build/index.js, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /Makefile, /README.md:  only add the anyalytics to production


[comment]: 6cf79a5b8e13e8c1e2919da9e334cc6c9275ab9b

[2016-12-18 19:25:44] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/node_modules/.bin/hulk, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/starter-template.html, /Makefile:  remove unused examples, update examples docs page, add starter template to examples, remove warning alert banner, add screenshots


[comment]: 80a752f52508ed8c2405da233c667210ed1d5379

[2016-12-18 19:25:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /Makefile:  add makefile to make it easier to publish to gh-pages...


[comment]: bd9221ddc0fa0c14da65df89f8f6fb6c88ef85a1

[2016-12-18 19:26:16] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  Merge pull request s added missing nav- prefixes to docs


[comment]: d633dbb44e40f402c85d4339bb3ac0e7069915eb

[2016-12-18 19:26:20] nkryptic made changes to /docs/components.html, /docs/templates/pages/components.mustache:  add nav- prefix to rest of docs


[comment]: ac581eebac209ce20591bac2f726f35a9b22d750

[2016-12-18 19:26:43] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /less/carousel.less:  large carousel images and marg bottom added


[comment]: 2d40b07afc62ce9d899a290ab33222fd18287190

[2016-12-18 19:26:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/buttons.less, /less/mixins.less, /less/responsive.less:  adding warning


[comment]: 2c8ca4f5e284d5160e021071ec5cda46710bb78d

[2016-12-18 19:26:52] Mark Otto made changes to /docs/assets/bootstrap.zip, /less/mixins.less:  add skew mix


[comment]: 9f5b619094e9023d775e2ebd438ed2d327baeda2

[2016-12-18 19:26:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add regular button dropdowns, rejigger the button dropdowns section to reflect change


[comment]: 9ba70796e2a25154689fa428d07018e877bbd6e4

[2016-12-18 19:26:55] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  remove top 5px padding from first inline radio/checkbox


[comment]: 8f448610a944efd134170f44e305ec6710bcff1a

[2016-12-18 19:27:05] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/upgrading.html, /less/navbar.less, /less/responsive.less:  rename vertical-divider to divider-vertical, add more space around the divider


[comment]: fae04c8ac1da675338c1cfaf3922223980667281

[2016-12-18 19:27:16] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/docs.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/grid.less, /less/mixins.less, /less/responsive.less, /less/variables.less:  add license for responsive and rebuild


[comment]: 15a1c0ce7988aaf715096760fa99eff7b23937f4

[2016-12-18 19:28:27] Mark Otto made changes to /docs/assets/css/docs.css, /docs/less.html, /docs/templates/pages/less.mustache:  add swatches to the color variables less docs page


[comment]: 99ac6ca08ed27126d2ad1dd4d0e820205aab9c48

[2016-12-18 19:28:42] Mark Otto made changes to /docs/components.html, /docs/download.html, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache:  update components page to include docs for the new navbar collapse feature, re-add responsive.less to downloader


[comment]: 475b985a0efaf534b56089f12c570d7861ce72f5

[2016-12-18 19:28:47] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  remove padding from first-child of inline radios/checkboxes


[comment]: 23e076c1bb73c4950d473cb36218937b2607bc13

[2016-12-18 19:28:55] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /less/bootstrap.less, /less/navbar.less, /less/responsive.less:  add a navbar button for toggling the nav items


[comment]: 296d06a285d91200b4063f3bdde65c094495ee24

[2016-12-18 19:29:10] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/forms.less, /less/responsive.less:  add checkbox/radio border for ios responsive


[comment]: f1dc214977ed2613565a0c4a9846864c84fb2602

[2016-12-18 19:29:21] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/modals.less:  increase padding on modal-header after decreasing h3 line-height


[comment]: cb8606f2c84adb57c82dd7bd401574a2376ff952

[2016-12-18 19:29:58] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js:  adding wells and close icon to the docs under misc components, with a new subnav style


[comment]: e726b231ba0c0c0effb13c9458842d64bda0e58c

[2016-12-18 19:30:01] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add toggle to docs for popover/tooltip


[comment]: 0255f47eb3f4967851d014a9ef6fdf49a37dc548

[2016-12-18 19:30:04] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /less/button-groups.less, /less/buttons.less, /less/forms.less, /less/navbar.less:  add zindex option for tooltips/popovers and fix modal zindex doc example


[comment]: 78120edf728ede35f2338b42ae30fff1bd7f086e

[2016-12-18 19:30:05] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  add clearfix to control-group for longer labels and any other unforeseen circumstances


[comment]: 800d0b24e08dec4835e7f4126701428c5c5bae2c

[2016-12-18 19:30:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /less/type.less:  remove page-header from docs and add to type.less


[comment]: 748696a5532100f7a45cbb0d6a138fae6afac5cb

[2016-12-18 19:30:35] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/build/index.js:  add missing paren


[comment]: 347a15b69aff9cf3f9bc5c47c9bcadb459eb895b

[2016-12-18 19:31:13] Pete Hopkins made changes to /less/buttons.less, /less/mixins.less, /less/sprites.less:  Cleans up IE7 inline margins for buttons and adds them for sprites, also fixes button padding for large/small sizes


[comment]: 70d95b1bd72a039d47695495aac6b71da17df7dc

[2016-12-18 19:31:16] Pete Hopkins made changes to /less/buttons.less:  Moves IE7-specific button padding to only apply to form controls


[comment]: 9d0328ff00a1fa28f58b3cefa826bed9e21ab580

[2016-12-18 19:31:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /img/glyphicons-halflings-sprite-white.png, /img/glyphicons-halflings-sprite.png, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /less/forms.less, /less/sprites.less:  adding outline callout as a fallback for IE--needs testing though, thought I already added this


[comment]: aa594501bd24d51181dc3504602aa4aaefb1cb60

[2016-12-18 19:31:33] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-typeahead.js:  change typeahead to data-source instead of data-data and add to docs


[comment]: af96da6e895974dd4bd6fb19cf0c6d7e16bf050d

[2016-12-18 19:32:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/js/application.js, /docs/base-css.html, /docs/download.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/download.mustache, /lib/sprites.less:  adding white sprites


[comment]: 43c8f41895cded171185f4f7ddac9d917f9912d2

[2016-12-18 19:32:31] Mark Otto made changes to /docs/download.html, /docs/templates/pages/download.mustache, /lib/buttons.less:  add values to inputs for grid variables on download page


[comment]: edef89f30efd73e5fca9952eef48136f8264aa93

[2016-12-18 19:32:43] Mark Otto made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /lib/buttons.less, /lib/labels.less:  move around some comments buttons.less, update labels to use correct variables, add snippet to docs about IE9


[comment]: 0ef4b6419fd83170dd62049a2850c5e8466635c9

[2016-12-18 19:32:55] Mark Otto made changes to /bootstrap-responsive.css, /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/mixins.less, /lib/variables.less:  overhaul frontpage jumbotron, add js for twitter buttons back in, fix up some form ids and classes, straighten out the use of primary button variable


[comment]: a4b8cc2a9c8c7f16c4a93e64d2a187d839bfbb40

[2016-12-18 19:33:26] Mark Otto made changes to /docs/assets/css/docs.css:  darken active state on subnav with scrollspy added


[comment]: 25519bacd56ee2507cdde727d85458e5e5ef7949

[2016-12-18 19:33:31] Jacob Thornton made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  rebuild + add spy to template


[comment]: d3c5dd4e6acc421e06ef72680e794cfd9d52a04a

[2016-12-18 19:33:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  updated comments forms.less and added uneditable-textarea class to extend uneditable-input


[comment]: 03d2128f5072791ca4578a4e50a4540df7c9d121

[2016-12-18 19:34:49] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/index.html, /docs/less.html, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /lib/type.less, /lib/variables.less:  Merge pull request s Fixed a nasty mailto typo and added jquery.tablesorter


[comment]: f4543ecb19f41f93db94e56601e0a4132ea4828f

[2016-12-18 19:35:06] Jacob Thornton made changes to /docs/templates/pages/upgrading.mustache:  add i18n to upgrading


[comment]: 72117c3f9751d9ccb7bebf76f8a5776c99a51857

[2016-12-18 19:35:12] Jacob Thornton made changes to /docs/templates/pages/less.mustache:  add i18n for less.mustache


[comment]: bc9c89f1577aea454111a01a3d7a565c4cc63ded

[2016-12-18 19:35:25] Gaëtan Muller made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/javascript.mustache, /lib/forms.less:  Start adding tag for Base CSS translation


[comment]: e829001e5cb488a7708878b074205fc41e82fc82

[2016-12-18 19:35:28] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/tests/vendor/jquery.js, /lib/forms.less:  attempt to fix select list alignment Firefox by removing padding. not quite fixed 100%, but getting there.


[comment]: b0bd1d82035c22031e75627df0d3853c9d1e285c

[2016-12-18 19:35:38] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/dropdowns.less:  add bottom-up styles to the dropdown menus


[comment]: f764aee4b919c28974dba7b91edac9a04172ba25

[2016-12-18 19:36:46] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/thumbnails.less, /lib/type.less, /Makefile:  add templates for doc generation


[comment]: a7bf0295fbf3ce9abc1ca44680f4a6eaf17339b5

[2016-12-18 19:37:02] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  remove dropdowns, add sub nav instead


[comment]: 05fdd43e41bae02c8d4006c075b6360599b4467c

[2016-12-18 19:37:45] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-popover.js:  Add testcase to popover This test case verifies that custom classes are respected.


[comment]: 373a54187ed5d1f5d00d725e6ef6b84d506f07a8

[2016-12-18 19:37:47] Jacob Thornton made changes to /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/img/bird.png, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/grid-18px.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/javascript.html, /js/bootstrap-carousel.js, /js/bootstrap-scrollspy.js, /js/bootstrap-typeahead.js, /lib/breadcrumbs.less, /lib/button-groups.less, /lib/buttons.less, /lib/carousel.less, /lib/dropdowns.less, /lib/navbar.less, /lib/navs.less, /lib/tables.less, /lib/tooltip.less, /lib/type.less, /lib/variables.less:  add ability to cycle carousel to a particular frame


[comment]: 1c014613a9924a3a3715821ff4b65531bee5b630

[2016-12-18 19:38:19] Nicolas Gallagher made changes to /.gitignore, /docs/javascript.html:  Add various always-ignore extensions, files, and folders to


[comment]: 51f5b7b8af6e0f6ef0dbe86528209cd664af240a

[2016-12-18 19:38:31] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /docs/javascript.html, /lib/accordion.less:  cleanup accordion css and add comments


[comment]: 6d916763f82be8c2d4f87842275170c12bea72ec

[2016-12-18 19:39:18] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/pager.less, /lib/pagination.less:  adding the pager component after rewriting the pagination docs and css


[comment]: 028726a9a3e2acd56195dacd903680db5d934b8e

[2016-12-18 19:39:24] Mark Otto made changes to /bootstrap.css, /lib/mixins.less:  add user-select mix


[comment]: ec7f8917b1bfa79dee54cd6c5f6cf0074764fce4

[2016-12-18 19:39:31] Chris Gunther made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html:  add Progress Bars to Components narbar dropdown


[comment]: 6f2f947a4309a8fdeb7067612447c0f1a15dcfd9

[2016-12-18 19:39:55] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/components.html, /docs/javascript.html, /docs/scaffolding.html, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js, /js/bootstrap-twipsy.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-twipsy.js, /lib/bootstrap.less, /lib/button-groups.less, /lib/tables.less, /lib/tooltip.less, /lib/twipsy.less, /lib/variables.less, /Makefile:  add build tool for js + rename twipsy to tooltip + lots of little doc cleanup


[comment]: eaa8220d70f84a710c9dfa1bd49a7c35bcab1a3b

[2016-12-18 19:40:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/bootstrap.less, /lib/scaffolding.less, /lib/utilities.less:  add utilities.less file for generic classes


[comment]: 6e8a3bba32312cb13cf70acca0575ff14651437e

[2016-12-18 19:40:15] Jacob Thornton made changes to /docs/javascript.html:  add note about firefox persisting disabled state on buttons


[comment]: f83240a8f93349c93582a96c4f4a7541388d6a80

[2016-12-18 19:40:25] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /docs/index.html, /js/bootstrap-carousel.js, /lib/navs.less, /lib/responsive.less, /lib/scaffolding.less, /lib/variables.less:  add slide and slid events + disable sliding during slide


[comment]: 21eb2dac8a650ba13dabb41fd2d221ff918cdd30

[2016-12-18 19:40:37] Mark Otto made changes to /docs/components.html:  add icons nav list example and markup


[comment]: 0bbb64be4dc7a168534e5a18f3a493002ed31293

[2016-12-18 19:40:45] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/scaffolding.html, /lib/navbar.less, /lib/type.less:  add nav class to tabs javascript demo


[comment]: 916761d56854ca4fcc8ea4afa68511fb26a93e4c

[2016-12-18 19:40:47] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/type.less:  fix styles on right aligned blockquote to flip padding and border appropriately


[comment]: ecffa038903412419163c7aed9299a7289ad14ad

[0000-00-00 00:00:00] Mark Otto made changes to /bootstrap.css, /docs/upgrading.html, /lib/navbar.less:  nuke unused code, add to upgrading page


[comment]: 1438b14f74fc30c3b9bd63bd54d3bcfe5ce33c3c

[2016-12-18 19:41:05] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/mixins.less, /lib/progress-bars.less:  overhauled docs to include example markup, add language around browser support and classes


[comment]: a339f0051b21f9e51d47c3eb1fd7d37f126e87a0

[2016-12-18 19:41:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/jquery.tablesorter.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-typeahead.js, /lib/forms.less, /lib/tables.less, /lib/tabs-pills.less:  fixing tablesorter styles by adding the jquery plug back to the lib, fixing the docs examples


[comment]: 7728f7b8241dc43292c3f897fdfe08a13f58e40b

[2016-12-18 19:41:34] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add html5 invalid state for super fancy errors via browser


[comment]: e594107f37ede1ea8bee05d8f4b22aeba89bf458

[2016-12-18 19:41:36] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /lib/dropdowns.less, /lib/modals.less, /lib/variables.less:  change up the z-indexing and add some popover/twipsy content to the test modal on the js docs to help avoid future bugs


[comment]: 8ccc3bcf03fedbe8c3a19a96c08a5cad6ae456e8

[2016-12-18 19:41:43] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/javascript.html, /docs/upgrading.html, /lib/button-groups.less, /lib/dropdowns.less, /lib/type.less:  overhauled dropdowns now require use of .caret for dropdown arrow, redid the button group docs section, added the split button dropdown docs section


[comment]: 969fbe71504f6a8159688634cce774d7ffc7ac67

[2016-12-18 19:42:26] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-twipsy.js:  Add a test case for issue The test case verifies that a custom class is respected.


[comment]: f07bcafd397dd39c5490e192ab7b52c49acd3d9b

[2016-12-18 19:42:27] Nicklas Ansman Giertz made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/scaffolding.html, /js/bootstrap-dropdown.js, /js/bootstrap-twipsy.js, /lib/buttons.less, /lib/dropdowns.less, /lib/forms.less, /lib/mixins.less, /lib/navbar.less, /lib/pagination.less, /lib/patterns.less, /lib/type.less:  Make twipsy respect custom classes when using a custom template If you had a custom class to the root object twipsy would overwrite that class so it removes only classes that twipsy adds.


[comment]: 90e3a706ba8c01462516efd3c60cd124620950b9

[2016-12-18 19:42:35] Mark Otto made changes to /docs/assets/js/application.js:  add jank js back to docs application.js for responsive dropdown topbar


[comment]: 23e5fc2133dd748ba4a7df52b598a24a2915811a

[2016-12-18 19:42:40] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /lib/forms.less, /lib/patterns.less:  Tweak the docs and address the new forms list of controls: radios and checkboxes are now hanging controls to wrap text properly


[comment]: a13ab64870f40a67ffd85532c30620f8001d0822

[2016-12-18 19:42:45] Mark Otto made changes to /docs/base-css.html:  add a quick little example of icons buttons


[comment]: 0c3bf7275cfe0757c876be6ba6f01cad31375923

[2016-12-18 19:43:12] Jacob Thornton made changes to /lib/mixins.less:  add quotes to courier new


[comment]: 53c6dbff0d6dd781df421f07acdd9e98719b41bf

[2016-12-18 19:43:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/forms.less, /lib/tables.less:  add appended input example to docs, fix help-text wrapping issue by clearing float


[comment]: 3426877c894b858d89e68c72bc300cd4f670c40f

[2016-12-18 19:43:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/mixins.less, /lib/pagination.less:  add ie7 inline block mix and add ability to center pagination


[comment]: 5801c4d766205c6f1579b9c45e733df5dba3b1fe

[2016-12-18 19:43:28] Mark Otto made changes to /lib/print.less, /Makefile:  capitalize Less makefile, add print less file


[comment]: 87ac818253a26bcf09fa55f78ae3f55759c54e64

[2016-12-18 19:44:05] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-collapse.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /lib/bootstrap.less, /lib/dropdowns.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/patterns.less, /lib/popovers.less, /lib/thumbnails.less, /lib/twipsy.less, /Makefile:  change above below to top bottom and add inside placement option


[comment]: c4364285e456013c4b66308fea86e0f1fb852817

[2016-12-18 19:44:39] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /lib/popovers.less, /lib/twipsy.less:  add default marg for popover and twipsy


[comment]: 0980a33b4703677e1aaf3cd949c0437512fa6f33

[2016-12-18 19:44:40] Jacob Thornton made changes to /bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-twipsy.js, /js/README.md:  update all to new on api + add animation support to tabs


[comment]: 5c8df1d2858c3d5f2cc65a80acaef5312b1ae87f

[2016-12-18 19:45:30] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/index.html, /lib/type.less:  updated index page to add featured sites, more docs tweaks


[comment]: 7b810bf9a617e1f02e073aafcc70857dc915ee59

[2016-12-18 19:45:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /lib/reset.less:  update js footer, add max-width to img


[comment]: 1d1805ee5cb188f0c70b6a27e227ea6caca62c8e

[2016-12-18 19:45:35] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  add jank js for prototyping new topbar to all docs pages


[comment]: 5f54e4aad15b406128356f5ddd9ac7aad583f928

[2016-12-18 19:45:44] Troy Murray made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tabs.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  Add code block for condensed table example


[comment]: 6e70d490e1c189518164d7f08035c34e21745715

[2016-12-18 19:46:02] Evan Meagher made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html:  Add vertical nav divider example components doc page.


[comment]: bc51c15709469fd0c2e78886a15e849626a8f191

[2016-12-18 19:46:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/scaffolding.html, /lib/tabs-pills.less:  adding temp idea for subnav to docs


[comment]: f2c40ee24d0caa26e79ed206370858918c603419

[2016-12-18 19:46:11] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /lib/tabs-pills.less:  adding step nav to components


[comment]: 90c190d4efedd4080c574b34bffdf54cd5b9ed88

[2016-12-18 19:46:14] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/type.less:  updates to add warning for bordered tables to docs, fix to spacing on prettyprint pre blocks


[comment]: 0c8d2e37e76db3d3b47ca9eb5340def031b9196b

[2016-12-18 19:46:15] Mark Otto made changes to /docs/base-css.html, /lib/patterns.less:  adding bordered table to docs and showing it works with colspan


[comment]: 61e84d8762d79befb2d75685705fd4e451a609fe

[2016-12-18 19:46:16] Evan Meagher made changes to /lib/patterns.less:  Add vertical nav divider.


[comment]: d48027d49567c2d38211c357d6fb8d6a5a9e8a7b

[2016-12-18 19:46:28] Jeff Adams made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add input width calculation fix from


[comment]: 7eb340ec589acd56ad960a020969822636c2bc54

[2016-12-18 19:46:30] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-collapse.js:  add code to reset data for collapsed element so that item can be intitialized with correct options


[comment]: 53ff2682cd95dd96fc1fbf234d7b0530127a464b

[2016-12-18 19:46:50] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-scrollspy.js:  clean up scrollspy a bit - add public api method


[comment]: 71654cbf69333c3cf6f0bb373121640c6f061d68

[2016-12-18 19:46:54] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-collapsible.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/README.md:  refactor alerts + add new readme which idefientifies goals for 2.0 js


[comment]: 721e7b85d750de950f4762a8c1cf6a26113eb373

[2016-12-18 19:47:07] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/min/bootstrap-alerts.min.js, /js/min/bootstrap-buttons.min.js, /js/min/bootstrap-dropdown.min.js, /js/min/bootstrap-modal.min.js, /js/min/bootstrap-popover.min.js, /js/min/bootstrap-scrollspy.min.js, /js/min/bootstrap-tabs.min.js, /js/min/bootstrap-twipsy.min.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add minified source to m dir js + add uglify to make process


[comment]: 36a7eb3851855b608266f301a63b561ac316bca9

[2016-12-18 19:47:13] Jacob Thornton made changes to /.gitignore, /js/bootstrap-popover.js, /Makefile:  add build script for minified files and allow elements to be returned to getContent and title popovers


[comment]: 275da020c275b2eb76ef28a1d210b6e6340e4e6e

[2016-12-18 19:47:54] Jon Stevens made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  added condensed example


[comment]: f03679805e843674736dd84ae165f96b2d6983e5

[2016-12-18 19:49:02] Jacob Thornton made changes to /bootstrap.css, /docs/index.html, /docs/javascript.html, /js/bootstrap-twipsy.js, /lib/forms.less:  update to jquery 1.7 + add toggle method to twipsy/popover


[comment]: c53347db79b190b9af67fa145be92def2862c9a1

[2016-12-18 19:49:05] Julian Birch made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /js/bootstrap-buttons.js, /js/bootstrap-popover.js, /lib/forms.less, /lib/patterns.less, /lib/scaffolding.less:  Add a missing bracket back in.


[comment]: 32086c7de59b9a17701aa689225e369d15ac454a

[2016-12-18 19:49:06] Jacob Thornton made changes to /docs/javascript.html:  add the tab-pane class back to example


[comment]: 79a01b7fcb15d6114c9ba15d5de9f9bd2dc8b983

[2016-12-18 19:49:15] Herman Schutte made changes to /docs/index.html:  Add correct description for bootstrap-buttons.js Javascript section


[comment]: 1b4b97d53015bc628a2eb001bcd569fb923a3c0c

[2016-12-18 19:49:31] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/google-code-prettify/prettify.css, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/scaffolding.less, /lib/tables.less, /Makefile:  rebuild css, add preserve-3d for faster animations, fix whitespace mixins.less


[comment]: 2534fee7538526e2b4e263258fe62953cf08f159

[2016-12-18 19:49:42] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  adding unofficial github buttons


[comment]: 169b4b5dcbca740951735a60cc5c46a1366c2652

[2016-12-18 19:50:13] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-popover.js, /js/bootstrap-twipsy.js:  add template option and make title an optional attribute for popover


[comment]: ea50e8aeeed6616a61a7e44d28fe60ced327be0c

[2016-12-18 19:50:15] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add active class to css for buttons, write new spec for button, use strict


[comment]: 61937a803b96748377dd49d50439d96d68a9e40c

[2016-12-18 19:50:29] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  adding resizable class and mix


[comment]: 9fd4e459fe829454c811118c64aa32eafd6e8b97

[2016-12-18 19:50:48] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/index.html:  adding more icons for the homepage for open source, twitter, and html5/css3


[comment]: f3128d0fa1f1f14104b7c4ffab54f083b99a108e

[2016-12-18 19:50:49] Mark Otto made changes to /bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/index.html, /lib/patterns.less:  overhauled the front page to feel a bit more marketing-like, added the awesome glyphicons to bring some life to the docs


[comment]: b4c894961c0b75361ead496f1686eb3cf41c5c97

[2016-12-18 19:51:01] Mark Otto made changes to /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/less.html, /docs/scaffolding.html:  address issue


[comment]: d4675bf4ef8019fc80e3b6816d3597c07cde81df

[2016-12-18 19:51:21] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  updating the docs to include more responsive fixes, adding rows to the responsive changes as well to undo negative marg


[comment]: 369b9720c6090985c678076eebb59c080c0ed27c

[2016-12-18 19:51:59] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/responsive-illustrations.png, /docs/index.html, /lib/type.less:  adding responsive stuff to docs to stub that out, updated type to make ul and ol margins match p tags


[comment]: 27cbe7f63a13fad987dc2547ef5b6f526ceb268c

[2016-12-18 19:52:02] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/type.less:  add abbr styles, overhaul type docs section to remove lots of verbose text and put emphasis on tables and more scannable content


[comment]: 1888511d676ced8f30743cc5b540f02257314bde

[2016-12-18 19:52:11] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/index.html:  updated docs to include quick links and twitter buttons, added updated blueprint pattern to background


[comment]: d1d38079589f2cda2b28cc9f5a3da86cbfabbf25

[2016-12-18 19:52:16] Mark Otto made changes to /lib/responsive.less:  add responsive.less file


[comment]: fbe22f05800a3ce4ae3a880914d8e03cb1e01d1b

[2016-12-18 19:52:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /lib/bootstrap.less:  updated index of docs to use html5 self closing tags, add responsive shell to bootstrap file


[comment]: e2a0ce2062b52bce362b68b5bd4dc2202ed397a8

[2016-12-18 19:52:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /docs/javascript.html, /lib/patterns.less:  adding new tabble stuff, still a huge work progress


[comment]: 770e7647d1372974a7e89d53259ce6b3a6ba8f68

[2016-12-18 19:52:43] Mark Otto made changes to /docs/index.html:  start adding examples to docs for alternate tabs and pills


[comment]: 831f279011fb0abf69a781541e6b7f33459ba26b

[2016-12-18 19:52:48] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  add extra states to the form examples


[comment]: f61fe3c4746ec09ff64756797fe6314be5f53b30

[2016-12-18 19:52:54] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  refactor fluid layout to be more specific to not interfere with modal content while adding right sidebar option


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 5c1527abc560d38e695eb8d643953a83fb37da7a

[2016-12-18 19:24:44] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/templates/pages/download.mustache, /less/patterns.less, /less/print.less:  remove unused css files and add scaffolding and hero-unit to the builder


[comment]: 5c1527abc560d38e695eb8d643953a83fb37da7a

[2016-12-18 19:24:44] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/download.html, /docs/templates/pages/download.mustache, /less/patterns.less, /less/print.less:  remove unused css files and add scaffolding and hero-unit to the builder


[comment]: 59016d2198d18904a02f122601dc828663c506b6

[2016-12-18 19:24:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/build/index.js, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /Makefile, /README.md:  only add the anyalytics to production


[comment]: 59016d2198d18904a02f122601dc828663c506b6

[2016-12-18 19:24:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/base-css.html, /docs/build/index.js, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /Makefile, /README.md:  only add the anyalytics to production


[comment]: 6cf79a5b8e13e8c1e2919da9e334cc6c9275ab9b

[2016-12-18 19:25:44] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/node_modules/.bin/hulk, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/starter-template.html, /Makefile:  remove unused examples, update examples docs page, add starter template to examples, remove warning alert banner, add screenshots


[comment]: 6cf79a5b8e13e8c1e2919da9e334cc6c9275ab9b

[2016-12-18 19:25:44] Mark Otto made changes to /.gitignore, /docs/assets/bootstrap.zip, /docs/assets/css/docs.css, /docs/assets/img/examples/bootstrap-example-fluid.jpg, /docs/assets/img/examples/bootstrap-example-hero.jpg, /docs/assets/img/examples/bootstrap-example-starter.jpg, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/build/node_modules/.bin/hulk, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/examples.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/starter-template.html, /Makefile:  remove unused examples, update examples docs page, add starter template to examples, remove warning alert banner, add screenshots


[comment]: 80a752f52508ed8c2405da233c667210ed1d5379

[2016-12-18 19:25:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /Makefile:  add makefile to make it easier to publish to gh-pages...


[comment]: 80a752f52508ed8c2405da233c667210ed1d5379

[2016-12-18 19:25:50] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/js/bootstrap-alert.js, /docs/assets/js/bootstrap-button.js, /docs/assets/js/bootstrap-carousel.js, /docs/assets/js/bootstrap-collapse.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tab.js, /docs/assets/js/bootstrap-tooltip.js, /docs/assets/js/bootstrap-transition.js, /docs/assets/js/bootstrap-typeahead.js, /docs/assets/js/jquery.js, /docs/assets/js/README.md, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /Makefile:  add makefile to make it easier to publish to gh-pages...


[comment]: bd9221ddc0fa0c14da65df89f8f6fb6c88ef85a1

[2016-12-18 19:26:16] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  Merge pull request s added missing nav- prefixes to docs


[comment]: bd9221ddc0fa0c14da65df89f8f6fb6c88ef85a1

[2016-12-18 19:26:16] Mark Otto made changes to /docs/components.html, /docs/templates/pages/components.mustache:  Merge pull request s added missing nav- prefixes to docs


[comment]: d633dbb44e40f402c85d4339bb3ac0e7069915eb

[2016-12-18 19:26:20] nkryptic made changes to /docs/components.html, /docs/templates/pages/components.mustache:  add nav- prefix to rest of docs


[comment]: d633dbb44e40f402c85d4339bb3ac0e7069915eb

[2016-12-18 19:26:20] nkryptic made changes to /docs/components.html, /docs/templates/pages/components.mustache:  add nav- prefix to rest of docs


[comment]: ac581eebac209ce20591bac2f726f35a9b22d750

[2016-12-18 19:26:43] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /less/carousel.less:  large carousel images and marg bottom added


[comment]: ac581eebac209ce20591bac2f726f35a9b22d750

[2016-12-18 19:26:43] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /docs/assets/img/bootstrap-mdo-sfmoma-01.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-02.jpg, /docs/assets/img/bootstrap-mdo-sfmoma-03.jpg, /less/carousel.less:  large carousel images and marg bottom added


[comment]: 2d40b07afc62ce9d899a290ab33222fd18287190

[2016-12-18 19:26:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/buttons.less, /less/mixins.less, /less/responsive.less:  adding warning


[comment]: 2d40b07afc62ce9d899a290ab33222fd18287190

[2016-12-18 19:26:47] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /less/buttons.less, /less/mixins.less, /less/responsive.less:  adding warning


[comment]: 2c8ca4f5e284d5160e021071ec5cda46710bb78d

[2016-12-18 19:26:52] Mark Otto made changes to /docs/assets/bootstrap.zip, /less/mixins.less:  add skew mix


[comment]: 2c8ca4f5e284d5160e021071ec5cda46710bb78d

[2016-12-18 19:26:52] Mark Otto made changes to /docs/assets/bootstrap.zip, /less/mixins.less:  add skew mix


[comment]: 9f5b619094e9023d775e2ebd438ed2d327baeda2

[2016-12-18 19:26:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add regular button dropdowns, rejigger the button dropdowns section to reflect change


[comment]: 9f5b619094e9023d775e2ebd438ed2d327baeda2

[2016-12-18 19:26:53] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/components.html, /docs/templates/pages/components.mustache:  add regular button dropdowns, rejigger the button dropdowns section to reflect change


[comment]: 9ba70796e2a25154689fa428d07018e877bbd6e4

[2016-12-18 19:26:55] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  remove top 5px padding from first inline radio/checkbox


[comment]: 9ba70796e2a25154689fa428d07018e877bbd6e4

[2016-12-18 19:26:55] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap.css, /less/forms.less:  remove top 5px padding from first inline radio/checkbox


[comment]: 8f448610a944efd134170f44e305ec6710bcff1a

[2016-12-18 19:27:05] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/upgrading.html, /less/navbar.less, /less/responsive.less:  rename vertical-divider to divider-vertical, add more space around the divider


[comment]: 8f448610a944efd134170f44e305ec6710bcff1a

[2016-12-18 19:27:05] Mark Otto made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/components.mustache, /docs/upgrading.html, /less/navbar.less, /less/responsive.less:  rename vertical-divider to divider-vertical, add more space around the divider


[comment]: fae04c8ac1da675338c1cfaf3922223980667281

[2016-12-18 19:27:16] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/docs.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/grid.less, /less/mixins.less, /less/responsive.less, /less/variables.less:  add license for responsive and rebuild


[comment]: fae04c8ac1da675338c1cfaf3922223980667281

[2016-12-18 19:27:16] Jacob Thornton made changes to /docs/assets/bootstrap.zip, /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/docs.css, /docs/components.html, /docs/templates/pages/components.mustache, /less/grid.less, /less/mixins.less, /less/responsive.less, /less/variables.less:  add license for responsive and rebuild


[comment]: 15a1c0ce7988aaf715096760fa99eff7b23937f4

[2016-12-18 19:28:27] Mark Otto made changes to /docs/assets/css/docs.css, /docs/less.html, /docs/templates/pages/less.mustache:  add swatches to the color variables less docs page


[comment]: 15a1c0ce7988aaf715096760fa99eff7b23937f4

[2016-12-18 19:28:27] Mark Otto made changes to /docs/assets/css/docs.css, /docs/less.html, /docs/templates/pages/less.mustache:  add swatches to the color variables less docs page


[comment]: 99ac6ca08ed27126d2ad1dd4d0e820205aab9c48

[2016-12-18 19:28:42] Mark Otto made changes to /docs/components.html, /docs/download.html, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache:  update components page to include docs for the new navbar collapse feature, re-add responsive.less to downloader


[comment]: 99ac6ca08ed27126d2ad1dd4d0e820205aab9c48

[2016-12-18 19:28:42] Mark Otto made changes to /docs/components.html, /docs/download.html, /docs/templates/pages/components.mustache, /docs/templates/pages/download.mustache:  update components page to include docs for the new navbar collapse feature, re-add responsive.less to downloader


[comment]: 475b985a0efaf534b56089f12c570d7861ce72f5

[2016-12-18 19:28:47] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  remove padding from first-child of inline radios/checkboxes


[comment]: 475b985a0efaf534b56089f12c570d7861ce72f5

[2016-12-18 19:28:47] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  remove padding from first-child of inline radios/checkboxes


[comment]: 23e076c1bb73c4950d473cb36218937b2607bc13

[2016-12-18 19:28:55] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /less/bootstrap.less, /less/navbar.less, /less/responsive.less:  add a navbar button for toggling the nav items


[comment]: 23e076c1bb73c4950d473cb36218937b2607bc13

[2016-12-18 19:28:55] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html, /less/bootstrap.less, /less/navbar.less, /less/responsive.less:  add a navbar button for toggling the nav items


[comment]: 296d06a285d91200b4063f3bdde65c094495ee24

[2016-12-18 19:29:10] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/forms.less, /less/responsive.less:  add checkbox/radio border for ios responsive


[comment]: 296d06a285d91200b4063f3bdde65c094495ee24

[2016-12-18 19:29:10] Mark Otto made changes to /docs/assets/css/bootstrap-responsive.css, /docs/assets/css/bootstrap.css, /less/forms.less, /less/responsive.less:  add checkbox/radio border for ios responsive


[comment]: f1dc214977ed2613565a0c4a9846864c84fb2602

[2016-12-18 19:29:21] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/modals.less:  increase padding on modal-header after decreasing h3 line-height


[comment]: f1dc214977ed2613565a0c4a9846864c84fb2602

[2016-12-18 19:29:21] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/modals.less:  increase padding on modal-header after decreasing h3 line-height


[comment]: cb8606f2c84adb57c82dd7bd401574a2376ff952

[2016-12-18 19:29:58] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js:  adding wells and close icon to the docs under misc components, with a new subnav style


[comment]: cb8606f2c84adb57c82dd7bd401574a2376ff952

[2016-12-18 19:29:58] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /js/bootstrap-typeahead.js:  adding wells and close icon to the docs under misc components, with a new subnav style


[comment]: e726b231ba0c0c0effb13c9458842d64bda0e58c

[2016-12-18 19:30:01] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add toggle to docs for popover/tooltip


[comment]: e726b231ba0c0c0effb13c9458842d64bda0e58c

[2016-12-18 19:30:01] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache:  add toggle to docs for popover/tooltip


[comment]: 0255f47eb3f4967851d014a9ef6fdf49a37dc548

[2016-12-18 19:30:04] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /less/button-groups.less, /less/buttons.less, /less/forms.less, /less/navbar.less:  add zindex option for tooltips/popovers and fix modal zindex doc example


[comment]: 0255f47eb3f4967851d014a9ef6fdf49a37dc548

[2016-12-18 19:30:04] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-tooltip.js, /less/button-groups.less, /less/buttons.less, /less/forms.less, /less/navbar.less:  add zindex option for tooltips/popovers and fix modal zindex doc example


[comment]: 78120edf728ede35f2338b42ae30fff1bd7f086e

[2016-12-18 19:30:05] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  add clearfix to control-group for longer labels and any other unforeseen circumstances


[comment]: 78120edf728ede35f2338b42ae30fff1bd7f086e

[2016-12-18 19:30:05] Mark Otto made changes to /docs/assets/css/bootstrap.css, /less/forms.less:  add clearfix to control-group for longer labels and any other unforeseen circumstances


[comment]: 800d0b24e08dec4835e7f4126701428c5c5bae2c

[2016-12-18 19:30:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /less/type.less:  remove page-header from docs and add to type.less


[comment]: 800d0b24e08dec4835e7f4126701428c5c5bae2c

[2016-12-18 19:30:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/css/docs.css, /less/type.less:  remove page-header from docs and add to type.less


[comment]: 748696a5532100f7a45cbb0d6a138fae6afac5cb

[2016-12-18 19:30:35] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/build/index.js:  add missing paren


[comment]: 748696a5532100f7a45cbb0d6a138fae6afac5cb

[2016-12-18 19:30:35] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/build/index.js:  add missing paren


[comment]: 347a15b69aff9cf3f9bc5c47c9bcadb459eb895b

[2016-12-18 19:31:13] Pete Hopkins made changes to /less/buttons.less, /less/mixins.less, /less/sprites.less:  Cleans up IE7 inline margins for buttons and adds them for sprites, also fixes button padding for large/small sizes


[comment]: 347a15b69aff9cf3f9bc5c47c9bcadb459eb895b

[2016-12-18 19:31:13] Pete Hopkins made changes to /less/buttons.less, /less/mixins.less, /less/sprites.less:  Cleans up IE7 inline margins for buttons and adds them for sprites, also fixes button padding for large/small sizes


[comment]: 70d95b1bd72a039d47695495aac6b71da17df7dc

[2016-12-18 19:31:16] Pete Hopkins made changes to /less/buttons.less:  Moves IE7-specific button padding to only apply to form controls


[comment]: 70d95b1bd72a039d47695495aac6b71da17df7dc

[2016-12-18 19:31:16] Pete Hopkins made changes to /less/buttons.less:  Moves IE7-specific button padding to only apply to form controls


[comment]: 9d0328ff00a1fa28f58b3cefa826bed9e21ab580

[2016-12-18 19:31:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /img/glyphicons-halflings-sprite-white.png, /img/glyphicons-halflings-sprite.png, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /less/forms.less, /less/sprites.less:  adding outline callout as a fallback for IE--needs testing though, thought I already added this


[comment]: 9d0328ff00a1fa28f58b3cefa826bed9e21ab580

[2016-12-18 19:31:28] Mark Otto made changes to /docs/assets/css/bootstrap.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons-halflings-white.png, /docs/assets/img/glyphicons-halflings.png, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /img/glyphicons-halflings-sprite-white.png, /img/glyphicons-halflings-sprite.png, /img/glyphicons-halflings-white.png, /img/glyphicons-halflings.png, /less/forms.less, /less/sprites.less:  adding outline callout as a fallback for IE--needs testing though, thought I already added this


[comment]: aa594501bd24d51181dc3504602aa4aaefb1cb60

[2016-12-18 19:31:33] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-typeahead.js:  change typeahead to data-source instead of data-data and add to docs


[comment]: aa594501bd24d51181dc3504602aa4aaefb1cb60

[2016-12-18 19:31:33] Jacob Thornton made changes to /docs/assets/css/bootstrap.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/bootstrap-typeahead.js:  change typeahead to data-source instead of data-data and add to docs


[comment]: af96da6e895974dd4bd6fb19cf0c6d7e16bf050d

[2016-12-18 19:32:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/js/application.js, /docs/base-css.html, /docs/download.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/download.mustache, /lib/sprites.less:  adding white sprites


[comment]: af96da6e895974dd4bd6fb19cf0c6d7e16bf050d

[2016-12-18 19:32:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/img/glyphicons-halflings-sprite-white.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/js/application.js, /docs/base-css.html, /docs/download.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/download.mustache, /lib/sprites.less:  adding white sprites


[comment]: 43c8f41895cded171185f4f7ddac9d917f9912d2

[2016-12-18 19:32:31] Mark Otto made changes to /docs/download.html, /docs/templates/pages/download.mustache, /lib/buttons.less:  add values to inputs for grid variables on download page


[comment]: 43c8f41895cded171185f4f7ddac9d917f9912d2

[2016-12-18 19:32:31] Mark Otto made changes to /docs/download.html, /docs/templates/pages/download.mustache, /lib/buttons.less:  add values to inputs for grid variables on download page


[comment]: edef89f30efd73e5fca9952eef48136f8264aa93

[2016-12-18 19:32:43] Mark Otto made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /lib/buttons.less, /lib/labels.less:  move around some comments buttons.less, update labels to use correct variables, add snippet to docs about IE9


[comment]: edef89f30efd73e5fca9952eef48136f8264aa93

[2016-12-18 19:32:43] Mark Otto made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/templates/pages/base-css.mustache, /lib/buttons.less, /lib/labels.less:  move around some comments buttons.less, update labels to use correct variables, add snippet to docs about IE9


[comment]: 0ef4b6419fd83170dd62049a2850c5e8466635c9

[2016-12-18 19:32:55] Mark Otto made changes to /bootstrap-responsive.css, /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/mixins.less, /lib/variables.less:  overhaul frontpage jumbotron, add js for twitter buttons back in, fix up some form ids and classes, straighten out the use of primary button variable


[comment]: 0ef4b6419fd83170dd62049a2850c5e8466635c9

[2016-12-18 19:32:55] Mark Otto made changes to /bootstrap-responsive.css, /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/less.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/mixins.less, /lib/variables.less:  overhaul frontpage jumbotron, add js for twitter buttons back in, fix up some form ids and classes, straighten out the use of primary button variable


[comment]: a4b8cc2a9c8c7f16c4a93e64d2a187d839bfbb40

[2016-12-18 19:33:26] Mark Otto made changes to /docs/assets/css/docs.css:  darken active state on subnav with scrollspy added


[comment]: a4b8cc2a9c8c7f16c4a93e64d2a187d839bfbb40

[2016-12-18 19:33:26] Mark Otto made changes to /docs/assets/css/docs.css:  darken active state on subnav with scrollspy added


[comment]: 25519bacd56ee2507cdde727d85458e5e5ef7949

[2016-12-18 19:33:31] Jacob Thornton made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  rebuild + add spy to template


[comment]: 25519bacd56ee2507cdde727d85458e5e5ef7949

[2016-12-18 19:33:31] Jacob Thornton made changes to /bootstrap-responsive.min.css, /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/download.html, /docs/examples.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/upgrading.html:  rebuild + add spy to template


[comment]: d3c5dd4e6acc421e06ef72680e794cfd9d52a04a

[2016-12-18 19:33:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  updated comments forms.less and added uneditable-textarea class to extend uneditable-input


[comment]: d3c5dd4e6acc421e06ef72680e794cfd9d52a04a

[2016-12-18 19:33:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  updated comments forms.less and added uneditable-textarea class to extend uneditable-input


[comment]: 03d2128f5072791ca4578a4e50a4540df7c9d121

[2016-12-18 19:34:49] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/index.html, /docs/less.html, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /lib/type.less, /lib/variables.less:  Merge pull request s Fixed a nasty mailto typo and added jquery.tablesorter


[comment]: 03d2128f5072791ca4578a4e50a4540df7c9d121

[2016-12-18 19:34:49] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/index.html, /docs/less.html, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /lib/type.less, /lib/variables.less:  Merge pull request s Fixed a nasty mailto typo and added jquery.tablesorter


[comment]: f4543ecb19f41f93db94e56601e0a4132ea4828f

[2016-12-18 19:35:06] Jacob Thornton made changes to /docs/templates/pages/upgrading.mustache:  add i18n to upgrading


[comment]: f4543ecb19f41f93db94e56601e0a4132ea4828f

[2016-12-18 19:35:06] Jacob Thornton made changes to /docs/templates/pages/upgrading.mustache:  add i18n to upgrading


[comment]: 72117c3f9751d9ccb7bebf76f8a5776c99a51857

[2016-12-18 19:35:12] Jacob Thornton made changes to /docs/templates/pages/less.mustache:  add i18n for less.mustache


[comment]: 72117c3f9751d9ccb7bebf76f8a5776c99a51857

[2016-12-18 19:35:12] Jacob Thornton made changes to /docs/templates/pages/less.mustache:  add i18n for less.mustache


[comment]: bc9c89f1577aea454111a01a3d7a565c4cc63ded

[2016-12-18 19:35:25] Gaëtan Muller made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/javascript.mustache, /lib/forms.less:  Start adding tag for Base CSS translation


[comment]: bc9c89f1577aea454111a01a3d7a565c4cc63ded

[2016-12-18 19:35:25] Gaëtan Muller made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/base-css.mustache, /docs/templates/pages/javascript.mustache, /lib/forms.less:  Start adding tag for Base CSS translation


[comment]: e829001e5cb488a7708878b074205fc41e82fc82

[2016-12-18 19:35:28] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/tests/vendor/jquery.js, /lib/forms.less:  attempt to fix select list alignment Firefox by removing padding. not quite fixed 100%, but getting there.


[comment]: e829001e5cb488a7708878b074205fc41e82fc82

[2016-12-18 19:35:28] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/templates/pages/javascript.mustache, /js/tests/vendor/jquery.js, /lib/forms.less:  attempt to fix select list alignment Firefox by removing padding. not quite fixed 100%, but getting there.


[comment]: b0bd1d82035c22031e75627df0d3853c9d1e285c

[2016-12-18 19:35:38] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/dropdowns.less:  add bottom-up styles to the dropdown menus


[comment]: b0bd1d82035c22031e75627df0d3853c9d1e285c

[2016-12-18 19:35:38] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/dropdowns.less:  add bottom-up styles to the dropdown menus


[comment]: f764aee4b919c28974dba7b91edac9a04172ba25

[2016-12-18 19:36:46] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/thumbnails.less, /lib/type.less, /Makefile:  add templates for doc generation


[comment]: f764aee4b919c28974dba7b91edac9a04172ba25

[2016-12-18 19:36:46] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/build/index.js, /docs/build/node_modules/.bin/hulk, /docs/build/node_modules/hogan.js/.gitmodules, /docs/build/node_modules/hogan.js/.git_ignore, /docs/build/node_modules/hogan.js/bin/hulk, /docs/build/node_modules/hogan.js/lib/compiler.js, /docs/build/node_modules/hogan.js/lib/hogan.js, /docs/build/node_modules/hogan.js/lib/template.js, /docs/build/node_modules/hogan.js/LICENSE, /docs/build/node_modules/hogan.js/Makefile, /docs/build/node_modules/hogan.js/package.json, /docs/build/node_modules/hogan.js/README.md, /docs/build/node_modules/hogan.js/test/html/list.html, /docs/build/node_modules/hogan.js/test/index.html, /docs/build/node_modules/hogan.js/test/index.js, /docs/build/node_modules/hogan.js/test/mustache.js, /docs/build/node_modules/hogan.js/test/spec.js, /docs/build/node_modules/hogan.js/test/spec/Changes, /docs/build/node_modules/hogan.js/test/spec/Rakefile, /docs/build/node_modules/hogan.js/test/spec/README.md, /docs/build/node_modules/hogan.js/test/spec/specs/comments.json, /docs/build/node_modules/hogan.js/test/spec/specs/comments.yml, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.json, /docs/build/node_modules/hogan.js/test/spec/specs/delimiters.yml, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.json, /docs/build/node_modules/hogan.js/test/spec/specs/interpolation.yml, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.json, /docs/build/node_modules/hogan.js/test/spec/specs/inverted.yml, /docs/build/node_modules/hogan.js/test/spec/specs/partials.json, /docs/build/node_modules/hogan.js/test/spec/specs/partials.yml, /docs/build/node_modules/hogan.js/test/spec/specs/sections.json, /docs/build/node_modules/hogan.js/test/spec/specs/sections.yml, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.json, /docs/build/node_modules/hogan.js/test/spec/specs/~lambdas.yml, /docs/build/node_modules/hogan.js/test/spec/TESTING.md, /docs/build/node_modules/hogan.js/test/templates/list.mustache, /docs/build/node_modules/hogan.js/tools/release.js, /docs/build/node_modules/hogan.js/tools/web_templates.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.0/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.js, /docs/build/node_modules/hogan.js/web/builds/1.0.3/hogan.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.amd.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.common.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.min.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/hogan-1.0.5.mustache.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.js, /docs/build/node_modules/hogan.js/web/builds/1.0.5/template-1.0.5.min.js, /docs/build/node_modules/hogan.js/web/favicon.ico, /docs/build/node_modules/hogan.js/web/images/logo.png, /docs/build/node_modules/hogan.js/web/images/noise.png, /docs/build/node_modules/hogan.js/web/images/small-hogan-icon.png, /docs/build/node_modules/hogan.js/web/images/stripes.png, /docs/build/node_modules/hogan.js/web/index.html.mustache, /docs/build/node_modules/hogan.js/web/stylesheets/layout.css, /docs/build/node_modules/hogan.js/web/stylesheets/skeleton.css, /docs/build/node_modules/hogan.js/wrappers/amd.js.mustache, /docs/build/node_modules/hogan.js/wrappers/common.js.mustache, /docs/build/node_modules/hogan.js/wrappers/js.mustache, /docs/build/node_modules/hogan.js/wrappers/mustache.js.mustache, /docs/build/package.json, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/templates/layout.mustache, /docs/templates/pages/base-css.mustache, /docs/templates/pages/components.mustache, /docs/templates/pages/index.mustache, /docs/templates/pages/javascript.mustache, /docs/templates/pages/less.mustache, /docs/templates/pages/scaffolding.mustache, /docs/templates/pages/upgrading.mustache, /docs/upgrading.html, /lib/buttons.less, /lib/forms.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/thumbnails.less, /lib/type.less, /Makefile:  add templates for doc generation


[comment]: a7bf0295fbf3ce9abc1ca44680f4a6eaf17339b5

[2016-12-18 19:37:02] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  remove dropdowns, add sub nav instead


[comment]: a7bf0295fbf3ce9abc1ca44680f4a6eaf17339b5

[2016-12-18 19:37:02] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  remove dropdowns, add sub nav instead


[comment]: 05fdd43e41bae02c8d4006c075b6360599b4467c

[2016-12-18 19:37:45] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-popover.js:  Add testcase to popover This test case verifies that custom classes are respected.


[comment]: 05fdd43e41bae02c8d4006c075b6360599b4467c

[2016-12-18 19:37:45] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-popover.js:  Add testcase to popover This test case verifies that custom classes are respected.


[comment]: 373a54187ed5d1f5d00d725e6ef6b84d506f07a8

[2016-12-18 19:37:47] Jacob Thornton made changes to /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/img/bird.png, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/grid-18px.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/javascript.html, /js/bootstrap-carousel.js, /js/bootstrap-scrollspy.js, /js/bootstrap-typeahead.js, /lib/breadcrumbs.less, /lib/button-groups.less, /lib/buttons.less, /lib/carousel.less, /lib/dropdowns.less, /lib/navbar.less, /lib/navs.less, /lib/tables.less, /lib/tooltip.less, /lib/type.less, /lib/variables.less:  add ability to cycle carousel to a particular frame


[comment]: 373a54187ed5d1f5d00d725e6ef6b84d506f07a8

[2016-12-18 19:37:47] Jacob Thornton made changes to /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/img/bird.png, /docs/assets/img/browsers.png, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/assets/img/glyphicons-halflings-sprite.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/grid-18px.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/less-small.png, /docs/assets/img/responsive-illustrations.png, /docs/javascript.html, /js/bootstrap-carousel.js, /js/bootstrap-scrollspy.js, /js/bootstrap-typeahead.js, /lib/breadcrumbs.less, /lib/button-groups.less, /lib/buttons.less, /lib/carousel.less, /lib/dropdowns.less, /lib/navbar.less, /lib/navs.less, /lib/tables.less, /lib/tooltip.less, /lib/type.less, /lib/variables.less:  add ability to cycle carousel to a particular frame


[comment]: 1c014613a9924a3a3715821ff4b65531bee5b630

[2016-12-18 19:38:19] Nicolas Gallagher made changes to /.gitignore, /docs/javascript.html:  Add various always-ignore extensions, files, and folders to


[comment]: 1c014613a9924a3a3715821ff4b65531bee5b630

[2016-12-18 19:38:19] Nicolas Gallagher made changes to /.gitignore, /docs/javascript.html:  Add various always-ignore extensions, files, and folders to


[comment]: 51f5b7b8af6e0f6ef0dbe86528209cd664af240a

[2016-12-18 19:38:31] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /docs/javascript.html, /lib/accordion.less:  cleanup accordion css and add comments


[comment]: 51f5b7b8af6e0f6ef0dbe86528209cd664af240a

[2016-12-18 19:38:31] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /docs/javascript.html, /lib/accordion.less:  cleanup accordion css and add comments


[comment]: 6d916763f82be8c2d4f87842275170c12bea72ec

[2016-12-18 19:39:18] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/pager.less, /lib/pagination.less:  adding the pager component after rewriting the pagination docs and css


[comment]: 6d916763f82be8c2d4f87842275170c12bea72ec

[2016-12-18 19:39:18] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/pager.less, /lib/pagination.less:  adding the pager component after rewriting the pagination docs and css


[comment]: 028726a9a3e2acd56195dacd903680db5d934b8e

[2016-12-18 19:39:24] Mark Otto made changes to /bootstrap.css, /lib/mixins.less:  add user-select mix


[comment]: 028726a9a3e2acd56195dacd903680db5d934b8e

[2016-12-18 19:39:24] Mark Otto made changes to /bootstrap.css, /lib/mixins.less:  add user-select mix


[comment]: ec7f8917b1bfa79dee54cd6c5f6cf0074764fce4

[2016-12-18 19:39:31] Chris Gunther made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html:  add Progress Bars to Components narbar dropdown


[comment]: ec7f8917b1bfa79dee54cd6c5f6cf0074764fce4

[2016-12-18 19:39:31] Chris Gunther made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html:  add Progress Bars to Components narbar dropdown


[comment]: 6f2f947a4309a8fdeb7067612447c0f1a15dcfd9

[2016-12-18 19:39:55] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/components.html, /docs/javascript.html, /docs/scaffolding.html, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js, /js/bootstrap-twipsy.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-twipsy.js, /lib/bootstrap.less, /lib/button-groups.less, /lib/tables.less, /lib/tooltip.less, /lib/twipsy.less, /lib/variables.less, /Makefile:  add build tool for js + rename twipsy to tooltip + lots of little doc cleanup


[comment]: 6f2f947a4309a8fdeb7067612447c0f1a15dcfd9

[2016-12-18 19:39:55] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/components.html, /docs/javascript.html, /docs/scaffolding.html, /js/bootstrap-popover.js, /js/bootstrap-tooltip.js, /js/bootstrap-twipsy.js, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-twipsy.js, /lib/bootstrap.less, /lib/button-groups.less, /lib/tables.less, /lib/tooltip.less, /lib/twipsy.less, /lib/variables.less, /Makefile:  add build tool for js + rename twipsy to tooltip + lots of little doc cleanup


[comment]: eaa8220d70f84a710c9dfa1bd49a7c35bcab1a3b

[2016-12-18 19:40:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/bootstrap.less, /lib/scaffolding.less, /lib/utilities.less:  add utilities.less file for generic classes


[comment]: eaa8220d70f84a710c9dfa1bd49a7c35bcab1a3b

[2016-12-18 19:40:06] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/bootstrap.less, /lib/scaffolding.less, /lib/utilities.less:  add utilities.less file for generic classes


[comment]: 6e8a3bba32312cb13cf70acca0575ff14651437e

[2016-12-18 19:40:15] Jacob Thornton made changes to /docs/javascript.html:  add note about firefox persisting disabled state on buttons


[comment]: 6e8a3bba32312cb13cf70acca0575ff14651437e

[2016-12-18 19:40:15] Jacob Thornton made changes to /docs/javascript.html:  add note about firefox persisting disabled state on buttons


[comment]: f83240a8f93349c93582a96c4f4a7541388d6a80

[2016-12-18 19:40:25] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /docs/index.html, /js/bootstrap-carousel.js, /lib/navs.less, /lib/responsive.less, /lib/scaffolding.less, /lib/variables.less:  add slide and slid events + disable sliding during slide


[comment]: f83240a8f93349c93582a96c4f4a7541388d6a80

[2016-12-18 19:40:25] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /docs/index.html, /js/bootstrap-carousel.js, /lib/navs.less, /lib/responsive.less, /lib/scaffolding.less, /lib/variables.less:  add slide and slid events + disable sliding during slide


[comment]: 21eb2dac8a650ba13dabb41fd2d221ff918cdd30

[2016-12-18 19:40:37] Mark Otto made changes to /docs/components.html:  add icons nav list example and markup


[comment]: 21eb2dac8a650ba13dabb41fd2d221ff918cdd30

[2016-12-18 19:40:37] Mark Otto made changes to /docs/components.html:  add icons nav list example and markup


[comment]: 0bbb64be4dc7a168534e5a18f3a493002ed31293

[2016-12-18 19:40:45] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/scaffolding.html, /lib/navbar.less, /lib/type.less:  add nav class to tabs javascript demo


[comment]: 0bbb64be4dc7a168534e5a18f3a493002ed31293

[2016-12-18 19:40:45] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /docs/scaffolding.html, /lib/navbar.less, /lib/type.less:  add nav class to tabs javascript demo


[comment]: 916761d56854ca4fcc8ea4afa68511fb26a93e4c

[2016-12-18 19:40:47] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/type.less:  fix styles on right aligned blockquote to flip padding and border appropriately


[comment]: 916761d56854ca4fcc8ea4afa68511fb26a93e4c

[2016-12-18 19:40:47] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/type.less:  fix styles on right aligned blockquote to flip padding and border appropriately


[comment]: ecffa038903412419163c7aed9299a7289ad14ad

[0000-00-00 00:00:00] Mark Otto made changes to /bootstrap.css, /docs/upgrading.html, /lib/navbar.less:  nuke unused code, add to upgrading page


[comment]: ecffa038903412419163c7aed9299a7289ad14ad

[0000-00-00 00:00:00] Mark Otto made changes to /bootstrap.css, /docs/upgrading.html, /lib/navbar.less:  nuke unused code, add to upgrading page


[comment]: 1438b14f74fc30c3b9bd63bd54d3bcfe5ce33c3c

[2016-12-18 19:41:05] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/mixins.less, /lib/progress-bars.less:  overhauled docs to include example markup, add language around browser support and classes


[comment]: 1438b14f74fc30c3b9bd63bd54d3bcfe5ce33c3c

[2016-12-18 19:41:05] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html, /lib/bootstrap.less, /lib/mixins.less, /lib/progress-bars.less:  overhauled docs to include example markup, add language around browser support and classes


[comment]: a339f0051b21f9e51d47c3eb1fd7d37f126e87a0

[2016-12-18 19:41:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/jquery.tablesorter.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-typeahead.js, /lib/forms.less, /lib/tables.less, /lib/tabs-pills.less:  fixing tablesorter styles by adding the jquery plug back to the lib, fixing the docs examples


[comment]: a339f0051b21f9e51d47c3eb1fd7d37f126e87a0

[2016-12-18 19:41:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/jquery.tablesorter.js, /docs/base-css.html, /docs/components.html, /docs/javascript.html, /js/bootstrap-typeahead.js, /js/tests/index.html, /js/tests/unit/bootstrap-typeahead.js, /lib/forms.less, /lib/tables.less, /lib/tabs-pills.less:  fixing tablesorter styles by adding the jquery plug back to the lib, fixing the docs examples


[comment]: 7728f7b8241dc43292c3f897fdfe08a13f58e40b

[2016-12-18 19:41:34] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add html5 invalid state for super fancy errors via browser


[comment]: 7728f7b8241dc43292c3f897fdfe08a13f58e40b

[2016-12-18 19:41:34] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add html5 invalid state for super fancy errors via browser


[comment]: e594107f37ede1ea8bee05d8f4b22aeba89bf458

[2016-12-18 19:41:36] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /lib/dropdowns.less, /lib/modals.less, /lib/variables.less:  change up the z-indexing and add some popover/twipsy content to the test modal on the js docs to help avoid future bugs


[comment]: e594107f37ede1ea8bee05d8f4b22aeba89bf458

[2016-12-18 19:41:36] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/javascript.html, /lib/dropdowns.less, /lib/modals.less, /lib/variables.less:  change up the z-indexing and add some popover/twipsy content to the test modal on the js docs to help avoid future bugs


[comment]: 8ccc3bcf03fedbe8c3a19a96c08a5cad6ae456e8

[2016-12-18 19:41:43] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/javascript.html, /docs/upgrading.html, /lib/button-groups.less, /lib/dropdowns.less, /lib/type.less:  overhauled dropdowns now require use of .caret for dropdown arrow, redid the button group docs section, added the split button dropdown docs section


[comment]: 8ccc3bcf03fedbe8c3a19a96c08a5cad6ae456e8

[2016-12-18 19:41:43] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /docs/javascript.html, /docs/upgrading.html, /lib/button-groups.less, /lib/dropdowns.less, /lib/type.less:  overhauled dropdowns now require use of .caret for dropdown arrow, redid the button group docs section, added the split button dropdown docs section


[comment]: 969fbe71504f6a8159688634cce774d7ffc7ac67

[2016-12-18 19:42:26] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-twipsy.js:  Add a test case for issue The test case verifies that a custom class is respected.


[comment]: 969fbe71504f6a8159688634cce774d7ffc7ac67

[2016-12-18 19:42:26] Nicklas Ansman Giertz made changes to /js/tests/unit/bootstrap-twipsy.js:  Add a test case for issue The test case verifies that a custom class is respected.


[comment]: f07bcafd397dd39c5490e192ab7b52c49acd3d9b

[2016-12-18 19:42:27] Nicklas Ansman Giertz made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/scaffolding.html, /js/bootstrap-dropdown.js, /js/bootstrap-twipsy.js, /lib/buttons.less, /lib/dropdowns.less, /lib/forms.less, /lib/mixins.less, /lib/navbar.less, /lib/pagination.less, /lib/patterns.less, /lib/type.less:  Make twipsy respect custom classes when using a custom template If you had a custom class to the root object twipsy would overwrite that class so it removes only classes that twipsy adds.


[comment]: f07bcafd397dd39c5490e192ab7b52c49acd3d9b

[2016-12-18 19:42:27] Nicklas Ansman Giertz made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/scaffolding.html, /js/bootstrap-dropdown.js, /js/bootstrap-twipsy.js, /lib/buttons.less, /lib/dropdowns.less, /lib/forms.less, /lib/mixins.less, /lib/navbar.less, /lib/pagination.less, /lib/patterns.less, /lib/type.less:  Make twipsy respect custom classes when using a custom template If you had a custom class to the root object twipsy would overwrite that class so it removes only classes that twipsy adds.


[comment]: 90e3a706ba8c01462516efd3c60cd124620950b9

[2016-12-18 19:42:35] Mark Otto made changes to /docs/assets/js/application.js:  add jank js back to docs application.js for responsive dropdown topbar


[comment]: 90e3a706ba8c01462516efd3c60cd124620950b9

[2016-12-18 19:42:35] Mark Otto made changes to /docs/assets/js/application.js:  add jank js back to docs application.js for responsive dropdown topbar


[comment]: 23e5fc2133dd748ba4a7df52b598a24a2915811a

[2016-12-18 19:42:40] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /lib/forms.less, /lib/patterns.less:  Tweak the docs and address the new forms list of controls: radios and checkboxes are now hanging controls to wrap text properly


[comment]: 23e5fc2133dd748ba4a7df52b598a24a2915811a

[2016-12-18 19:42:40] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/base-css.html, /lib/forms.less, /lib/patterns.less:  Tweak the docs and address the new forms list of controls: radios and checkboxes are now hanging controls to wrap text properly


[comment]: a13ab64870f40a67ffd85532c30620f8001d0822

[2016-12-18 19:42:45] Mark Otto made changes to /docs/base-css.html:  add a quick little example of icons buttons


[comment]: a13ab64870f40a67ffd85532c30620f8001d0822

[2016-12-18 19:42:45] Mark Otto made changes to /docs/base-css.html:  add a quick little example of icons buttons


[comment]: 0c3bf7275cfe0757c876be6ba6f01cad31375923

[2016-12-18 19:43:12] Jacob Thornton made changes to /lib/mixins.less:  add quotes to courier new


[comment]: 0c3bf7275cfe0757c876be6ba6f01cad31375923

[2016-12-18 19:43:12] Jacob Thornton made changes to /lib/mixins.less:  add quotes to courier new


[comment]: 53c6dbff0d6dd781df421f07acdd9e98719b41bf

[2016-12-18 19:43:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/forms.less, /lib/tables.less:  add appended input example to docs, fix help-text wrapping issue by clearing float


[comment]: 53c6dbff0d6dd781df421f07acdd9e98719b41bf

[2016-12-18 19:43:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/forms.less, /lib/tables.less:  add appended input example to docs, fix help-text wrapping issue by clearing float


[comment]: 3426877c894b858d89e68c72bc300cd4f670c40f

[2016-12-18 19:43:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/mixins.less, /lib/pagination.less:  add ie7 inline block mix and add ability to center pagination


[comment]: 3426877c894b858d89e68c72bc300cd4f670c40f

[2016-12-18 19:43:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /lib/mixins.less, /lib/pagination.less:  add ie7 inline block mix and add ability to center pagination


[comment]: 5801c4d766205c6f1579b9c45e733df5dba3b1fe

[2016-12-18 19:43:28] Mark Otto made changes to /lib/print.less, /Makefile:  capitalize Less makefile, add print less file


[comment]: 5801c4d766205c6f1579b9c45e733df5dba3b1fe

[2016-12-18 19:43:28] Mark Otto made changes to /lib/print.less, /Makefile:  capitalize Less makefile, add print less file


[comment]: 87ac818253a26bcf09fa55f78ae3f55759c54e64

[2016-12-18 19:44:05] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-collapse.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /lib/bootstrap.less, /lib/dropdowns.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/patterns.less, /lib/popovers.less, /lib/thumbnails.less, /lib/twipsy.less, /Makefile:  change above below to top bottom and add inside placement option


[comment]: 87ac818253a26bcf09fa55f78ae3f55759c54e64

[2016-12-18 19:44:05] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /docs/upgrading.html, /js/bootstrap-alert.js, /js/bootstrap-collapse.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /lib/bootstrap.less, /lib/dropdowns.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/patterns.less, /lib/popovers.less, /lib/thumbnails.less, /lib/twipsy.less, /Makefile:  change above below to top bottom and add inside placement option


[comment]: c4364285e456013c4b66308fea86e0f1fb852817

[2016-12-18 19:44:39] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /lib/popovers.less, /lib/twipsy.less:  add default marg for popover and twipsy


[comment]: c4364285e456013c4b66308fea86e0f1fb852817

[2016-12-18 19:44:39] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /lib/popovers.less, /lib/twipsy.less:  add default marg for popover and twipsy


[comment]: 0980a33b4703677e1aaf3cd949c0437512fa6f33

[2016-12-18 19:44:40] Jacob Thornton made changes to /bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-twipsy.js, /js/README.md:  update all to new on api + add animation support to tabs


[comment]: 0980a33b4703677e1aaf3cd949c0437512fa6f33

[2016-12-18 19:44:40] Jacob Thornton made changes to /bootstrap.css, /docs/assets/js/application.js, /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-twipsy.js, /js/README.md:  update all to new on api + add animation support to tabs


[comment]: 5c8df1d2858c3d5f2cc65a80acaef5312b1ae87f

[2016-12-18 19:45:30] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/index.html, /lib/type.less:  updated index page to add featured sites, more docs tweaks


[comment]: 5c8df1d2858c3d5f2cc65a80acaef5312b1ae87f

[2016-12-18 19:45:30] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/example-sites/bartop.png, /docs/assets/img/example-sites/fleetio.png, /docs/assets/img/example-sites/jshint.png, /docs/assets/img/example-sites/kippt.png, /docs/assets/img/example-sites/railwayjs.png, /docs/assets/img/example-sites/totalwireframe.png, /docs/index.html, /lib/type.less:  updated index page to add featured sites, more docs tweaks


[comment]: 7b810bf9a617e1f02e073aafcc70857dc915ee59

[2016-12-18 19:45:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /lib/reset.less:  update js footer, add max-width to img


[comment]: 7b810bf9a617e1f02e073aafcc70857dc915ee59

[2016-12-18 19:45:33] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /lib/reset.less:  update js footer, add max-width to img


[comment]: 1d1805ee5cb188f0c70b6a27e227ea6caca62c8e

[2016-12-18 19:45:35] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  add jank js for prototyping new topbar to all docs pages


[comment]: 1d1805ee5cb188f0c70b6a27e227ea6caca62c8e

[2016-12-18 19:45:35] Mark Otto made changes to /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html:  add jank js for prototyping new topbar to all docs pages


[comment]: 5f54e4aad15b406128356f5ddd9ac7aad583f928

[2016-12-18 19:45:44] Troy Murray made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tabs.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  Add code block for condensed table example


[comment]: 5f54e4aad15b406128356f5ddd9ac7aad583f928

[2016-12-18 19:45:44] Troy Murray made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-carousel.js, /js/bootstrap-collapse.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tab.js, /js/bootstrap-tabs.js, /js/bootstrap-transition.js, /js/bootstrap-twipsy.js, /js/README.md, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  Add code block for condensed table example


[comment]: 6e70d490e1c189518164d7f08035c34e21745715

[2016-12-18 19:46:02] Evan Meagher made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html:  Add vertical nav divider example components doc page.


[comment]: 6e70d490e1c189518164d7f08035c34e21745715

[2016-12-18 19:46:02] Evan Meagher made changes to /bootstrap.css, /bootstrap.min.css, /docs/components.html:  Add vertical nav divider example components doc page.


[comment]: bc51c15709469fd0c2e78886a15e849626a8f191

[2016-12-18 19:46:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/scaffolding.html, /lib/tabs-pills.less:  adding temp idea for subnav to docs


[comment]: bc51c15709469fd0c2e78886a15e849626a8f191

[2016-12-18 19:46:10] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/scaffolding.html, /lib/tabs-pills.less:  adding temp idea for subnav to docs


[comment]: f2c40ee24d0caa26e79ed206370858918c603419

[2016-12-18 19:46:11] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /lib/tabs-pills.less:  adding step nav to components


[comment]: f2c40ee24d0caa26e79ed206370858918c603419

[2016-12-18 19:46:11] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/components.html, /lib/tabs-pills.less:  adding step nav to components


[comment]: 90c190d4efedd4080c574b34bffdf54cd5b9ed88

[2016-12-18 19:46:14] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/type.less:  updates to add warning for bordered tables to docs, fix to spacing on prettyprint pre blocks


[comment]: 90c190d4efedd4080c574b34bffdf54cd5b9ed88

[2016-12-18 19:46:14] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/base-css.html, /lib/type.less:  updates to add warning for bordered tables to docs, fix to spacing on prettyprint pre blocks


[comment]: 0c8d2e37e76db3d3b47ca9eb5340def031b9196b

[2016-12-18 19:46:15] Mark Otto made changes to /docs/base-css.html, /lib/patterns.less:  adding bordered table to docs and showing it works with colspan


[comment]: 0c8d2e37e76db3d3b47ca9eb5340def031b9196b

[2016-12-18 19:46:15] Mark Otto made changes to /docs/base-css.html, /lib/patterns.less:  adding bordered table to docs and showing it works with colspan


[comment]: 61e84d8762d79befb2d75685705fd4e451a609fe

[2016-12-18 19:46:16] Evan Meagher made changes to /lib/patterns.less:  Add vertical nav divider.


[comment]: 61e84d8762d79befb2d75685705fd4e451a609fe

[2016-12-18 19:46:16] Evan Meagher made changes to /lib/patterns.less:  Add vertical nav divider.


[comment]: d48027d49567c2d38211c357d6fb8d6a5a9e8a7b

[2016-12-18 19:46:28] Jeff Adams made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add input width calculation fix from


[comment]: d48027d49567c2d38211c357d6fb8d6a5a9e8a7b

[2016-12-18 19:46:28] Jeff Adams made changes to /bootstrap.css, /bootstrap.min.css, /lib/forms.less:  add input width calculation fix from


[comment]: 7eb340ec589acd56ad960a020969822636c2bc54

[2016-12-18 19:46:30] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-collapse.js:  add code to reset data for collapsed element so that item can be intitialized with correct options


[comment]: 7eb340ec589acd56ad960a020969822636c2bc54

[2016-12-18 19:46:30] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alert.js, /js/bootstrap-alerts.js, /js/bootstrap-button.js, /js/bootstrap-buttons.js, /js/bootstrap-collapse.js:  add code to reset data for collapsed element so that item can be intitialized with correct options


[comment]: 53ff2682cd95dd96fc1fbf234d7b0530127a464b

[2016-12-18 19:46:50] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-scrollspy.js:  clean up scrollspy a bit - add public api method


[comment]: 53ff2682cd95dd96fc1fbf234d7b0530127a464b

[2016-12-18 19:46:50] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-scrollspy.js:  clean up scrollspy a bit - add public api method


[comment]: 71654cbf69333c3cf6f0bb373121640c6f061d68

[2016-12-18 19:46:54] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-collapsible.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/README.md:  refactor alerts + add new readme which idefientifies goals for 2.0 js


[comment]: 71654cbf69333c3cf6f0bb373121640c6f061d68

[2016-12-18 19:46:54] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-collapsible.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/README.md:  refactor alerts + add new readme which idefientifies goals for 2.0 js


[comment]: 721e7b85d750de950f4762a8c1cf6a26113eb373

[2016-12-18 19:47:07] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/min/bootstrap-alerts.min.js, /js/min/bootstrap-buttons.min.js, /js/min/bootstrap-dropdown.min.js, /js/min/bootstrap-modal.min.js, /js/min/bootstrap-popover.min.js, /js/min/bootstrap-scrollspy.min.js, /js/min/bootstrap-tabs.min.js, /js/min/bootstrap-twipsy.min.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add minified source to m dir js + add uglify to make process


[comment]: 721e7b85d750de950f4762a8c1cf6a26113eb373

[2016-12-18 19:47:07] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/less-logo-large.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/min/bootstrap-alerts.min.js, /js/min/bootstrap-buttons.min.js, /js/min/bootstrap-dropdown.min.js, /js/min/bootstrap-modal.min.js, /js/min/bootstrap-popover.min.js, /js/min/bootstrap-scrollspy.min.js, /js/min/bootstrap-tabs.min.js, /js/min/bootstrap-twipsy.min.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/breadcrumbs.less, /lib/forms.less, /lib/media-grids.less, /lib/mixins.less, /lib/modals.less, /lib/pagination.less, /lib/patterns.less, /lib/popovers.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/tabs-pills.less, /lib/twipsy.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add minified source to m dir js + add uglify to make process


[comment]: 36a7eb3851855b608266f301a63b561ac316bca9

[2016-12-18 19:47:13] Jacob Thornton made changes to /.gitignore, /js/bootstrap-popover.js, /Makefile:  add build script for minified files and allow elements to be returned to getContent and title popovers


[comment]: 36a7eb3851855b608266f301a63b561ac316bca9

[2016-12-18 19:47:13] Jacob Thornton made changes to /.gitignore, /js/bootstrap-popover.js, /Makefile:  add build script for minified files and allow elements to be returned to getContent and title popovers


[comment]: 275da020c275b2eb76ef28a1d210b6e6340e4e6e

[2016-12-18 19:47:54] Jon Stevens made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  added condensed example


[comment]: 275da020c275b2eb76ef28a1d210b6e6340e4e6e

[2016-12-18 19:47:54] Jon Stevens made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  added condensed example


[comment]: f03679805e843674736dd84ae165f96b2d6983e5

[2016-12-18 19:49:02] Jacob Thornton made changes to /bootstrap.css, /docs/index.html, /docs/javascript.html, /js/bootstrap-twipsy.js, /lib/forms.less:  update to jquery 1.7 + add toggle method to twipsy/popover


[comment]: f03679805e843674736dd84ae165f96b2d6983e5

[2016-12-18 19:49:02] Jacob Thornton made changes to /bootstrap.css, /docs/index.html, /docs/javascript.html, /js/bootstrap-twipsy.js, /lib/forms.less:  update to jquery 1.7 + add toggle method to twipsy/popover


[comment]: c53347db79b190b9af67fa145be92def2862c9a1

[2016-12-18 19:49:05] Julian Birch made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /js/bootstrap-buttons.js, /js/bootstrap-popover.js, /lib/forms.less, /lib/patterns.less, /lib/scaffolding.less:  Add a missing bracket back in.


[comment]: c53347db79b190b9af67fa145be92def2862c9a1

[2016-12-18 19:49:05] Julian Birch made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /js/bootstrap-buttons.js, /js/bootstrap-popover.js, /lib/forms.less, /lib/patterns.less, /lib/scaffolding.less:  Add a missing bracket back in.


[comment]: 32086c7de59b9a17701aa689225e369d15ac454a

[2016-12-18 19:49:06] Jacob Thornton made changes to /docs/javascript.html:  add the tab-pane class back to example


[comment]: 32086c7de59b9a17701aa689225e369d15ac454a

[2016-12-18 19:49:06] Jacob Thornton made changes to /docs/javascript.html:  add the tab-pane class back to example


[comment]: 79a01b7fcb15d6114c9ba15d5de9f9bd2dc8b983

[2016-12-18 19:49:15] Herman Schutte made changes to /docs/index.html:  Add correct description for bootstrap-buttons.js Javascript section


[comment]: 79a01b7fcb15d6114c9ba15d5de9f9bd2dc8b983

[2016-12-18 19:49:15] Herman Schutte made changes to /docs/index.html:  Add correct description for bootstrap-buttons.js Javascript section


[comment]: 1b4b97d53015bc628a2eb001bcd569fb923a3c0c

[2016-12-18 19:49:31] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/google-code-prettify/prettify.css, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/scaffolding.less, /lib/tables.less, /Makefile:  rebuild css, add preserve-3d for faster animations, fix whitespace mixins.less


[comment]: 1b4b97d53015bc628a2eb001bcd569fb923a3c0c

[2016-12-18 19:49:31] Jacob Thornton made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/js/google-code-prettify/prettify.css, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/scaffolding.less, /lib/tables.less, /Makefile:  rebuild css, add preserve-3d for faster animations, fix whitespace mixins.less


[comment]: 2534fee7538526e2b4e263258fe62953cf08f159

[2016-12-18 19:49:42] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  adding unofficial github buttons


[comment]: 2534fee7538526e2b4e263258fe62953cf08f159

[2016-12-18 19:49:42] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/github-16px.png, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  adding unofficial github buttons


[comment]: 169b4b5dcbca740951735a60cc5c46a1366c2652

[2016-12-18 19:50:13] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-popover.js, /js/bootstrap-twipsy.js:  add template option and make title an optional attribute for popover


[comment]: 169b4b5dcbca740951735a60cc5c46a1366c2652

[2016-12-18 19:50:13] Jacob Thornton made changes to /docs/javascript.html, /js/bootstrap-popover.js, /js/bootstrap-twipsy.js:  add template option and make title an optional attribute for popover


[comment]: ea50e8aeeed6616a61a7e44d28fe60ced327be0c

[2016-12-18 19:50:15] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add active class to css for buttons, write new spec for button, use strict


[comment]: ea50e8aeeed6616a61a7e44d28fe60ced327be0c

[2016-12-18 19:50:15] Jacob Thornton made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-buttons.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-buttons.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /LICENSE, /Makefile, /README.md:  add active class to css for buttons, write new spec for button, use strict


[comment]: 61937a803b96748377dd49d50439d96d68a9e40c

[2016-12-18 19:50:29] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  adding resizable class and mix


[comment]: 61937a803b96748377dd49d50439d96d68a9e40c

[2016-12-18 19:50:29] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/assets/js/google-code-prettify/prettify.css, /docs/base-css.html, /docs/components.html, /docs/index.html, /docs/javascript.html, /docs/less.html, /docs/scaffolding.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  adding resizable class and mix


[comment]: 9fd4e459fe829454c811118c64aa32eafd6e8b97

[2016-12-18 19:50:48] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/index.html:  adding more icons for the homepage for open source, twitter, and html5/css3


[comment]: 9fd4e459fe829454c811118c64aa32eafd6e8b97

[2016-12-18 19:50:48] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/icon-css3.png, /docs/assets/img/icon-github.png, /docs/assets/img/icon-html5.png, /docs/assets/img/icon-twitter.png, /docs/index.html:  adding more icons for the homepage for open source, twitter, and html5/css3


[comment]: f3128d0fa1f1f14104b7c4ffab54f083b99a108e

[2016-12-18 19:50:49] Mark Otto made changes to /bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/index.html, /lib/patterns.less:  overhauled the front page to feel a bit more marketing-like, added the awesome glyphicons to bring some life to the docs


[comment]: f3128d0fa1f1f14104b7c4ffab54f083b99a108e

[2016-12-18 19:50:49] Mark Otto made changes to /bootstrap.css, /docs/assets/css/docs.css, /docs/assets/img/glyphicons/glyphicons_009_magic.png, /docs/assets/img/glyphicons/glyphicons_042_group.png, /docs/assets/img/glyphicons/glyphicons_079_podium.png, /docs/assets/img/glyphicons/glyphicons_082_roundabout.png, /docs/assets/img/glyphicons/glyphicons_155_show_thumbnails.png, /docs/assets/img/glyphicons/glyphicons_163_iphone.png, /docs/assets/img/glyphicons/glyphicons_214_resize_small.png, /docs/assets/img/glyphicons/glyphicons_266_book_open.png, /docs/index.html, /lib/patterns.less:  overhauled the front page to feel a bit more marketing-like, added the awesome glyphicons to bring some life to the docs


[comment]: b4c894961c0b75361ead496f1686eb3cf41c5c97

[2016-12-18 19:51:01] Mark Otto made changes to /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/less.html, /docs/scaffolding.html:  address issue


[comment]: b4c894961c0b75361ead496f1686eb3cf41c5c97

[2016-12-18 19:51:01] Mark Otto made changes to /docs/assets/css/docs.css, /docs/base-css.html, /docs/components.html, /docs/less.html, /docs/scaffolding.html:  address issue


[comment]: d4675bf4ef8019fc80e3b6816d3597c07cde81df

[2016-12-18 19:51:21] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  updating the docs to include more responsive fixes, adding rows to the responsive changes as well to undo negative marg


[comment]: d4675bf4ef8019fc80e3b6816d3597c07cde81df

[2016-12-18 19:51:21] Mark Otto made changes to /.gitignore, /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/assets/img/responsive-illustrations.png, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-accordion.js, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-transitions.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/bootstrap.less, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/responsive.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  updating the docs to include more responsive fixes, adding rows to the responsive changes as well to undo negative marg


[comment]: 369b9720c6090985c678076eebb59c080c0ed27c

[2016-12-18 19:51:59] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/responsive-illustrations.png, /docs/index.html, /lib/type.less:  adding responsive stuff to docs to stub that out, updated type to make ul and ol margins match p tags


[comment]: 369b9720c6090985c678076eebb59c080c0ed27c

[2016-12-18 19:51:59] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/img/responsive-illustrations.png, /docs/index.html, /lib/type.less:  adding responsive stuff to docs to stub that out, updated type to make ul and ol margins match p tags


[comment]: 27cbe7f63a13fad987dc2547ef5b6f526ceb268c

[2016-12-18 19:52:02] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/type.less:  add abbr styles, overhaul type docs section to remove lots of verbose text and put emphasis on tables and more scannable content


[comment]: 27cbe7f63a13fad987dc2547ef5b6f526ceb268c

[2016-12-18 19:52:02] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/type.less:  add abbr styles, overhaul type docs section to remove lots of verbose text and put emphasis on tables and more scannable content


[comment]: 1888511d676ced8f30743cc5b540f02257314bde

[2016-12-18 19:52:11] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/index.html:  updated docs to include quick links and twitter buttons, added updated blueprint pattern to background


[comment]: 1888511d676ced8f30743cc5b540f02257314bde

[2016-12-18 19:52:11] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/grid-18px-masked.png, /docs/index.html:  updated docs to include quick links and twitter buttons, added updated blueprint pattern to background


[comment]: d1d38079589f2cda2b28cc9f5a3da86cbfabbf25

[2016-12-18 19:52:16] Mark Otto made changes to /lib/responsive.less:  add responsive.less file


[comment]: d1d38079589f2cda2b28cc9f5a3da86cbfabbf25

[2016-12-18 19:52:16] Mark Otto made changes to /lib/responsive.less:  add responsive.less file


[comment]: fbe22f05800a3ce4ae3a880914d8e03cb1e01d1b

[2016-12-18 19:52:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /lib/bootstrap.less:  updated index of docs to use html5 self closing tags, add responsive shell to bootstrap file


[comment]: fbe22f05800a3ce4ae3a880914d8e03cb1e01d1b

[2016-12-18 19:52:20] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /lib/bootstrap.less:  updated index of docs to use html5 self closing tags, add responsive shell to bootstrap file


[comment]: e2a0ce2062b52bce362b68b5bd4dc2202ed397a8

[2016-12-18 19:52:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /docs/javascript.html, /lib/patterns.less:  adding new tabble stuff, still a huge work progress


[comment]: e2a0ce2062b52bce362b68b5bd4dc2202ed397a8

[2016-12-18 19:52:25] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /docs/javascript.html, /lib/patterns.less:  adding new tabble stuff, still a huge work progress


[comment]: 770e7647d1372974a7e89d53259ce6b3a6ba8f68

[2016-12-18 19:52:43] Mark Otto made changes to /docs/index.html:  start adding examples to docs for alternate tabs and pills


[comment]: 770e7647d1372974a7e89d53259ce6b3a6ba8f68

[2016-12-18 19:52:43] Mark Otto made changes to /docs/index.html:  start adding examples to docs for alternate tabs and pills


[comment]: 831f279011fb0abf69a781541e6b7f33459ba26b

[2016-12-18 19:52:48] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  add extra states to the form examples


[comment]: 831f279011fb0abf69a781541e6b7f33459ba26b

[2016-12-18 19:52:48] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  add extra states to the form examples


[comment]: f61fe3c4746ec09ff64756797fe6314be5f53b30

[2016-12-18 19:52:54] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  refactor fluid layout to be more specific to not interfere with modal content while adding right sidebar option


[comment]: f61fe3c4746ec09ff64756797fe6314be5f53b30

[2016-12-18 19:52:54] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid-reverse.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-tabs.js, /lib/forms.less, /lib/mixins.less, /lib/patterns.less, /lib/reset.less, /lib/scaffolding.less, /lib/tables.less, /lib/type.less, /lib/variables.less, /Makefile:  refactor fluid layout to be more specific to not interfere with modal content while adding right sidebar option


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: 8f0671adfb70a7037dfcecf84e584ae38fc89b27

[2016-12-18 19:53:03] Mark Otto made changes to /js/bootstrap-dropdown.js:  Add jquery.ready hook after defining plugin, to avoid breakage when used with modernizr/yepnope  See https://gist.github.com/1258742 for an example, which results  the error  TypeError: Object has no method It looks like these circumstances, the functions hooked into jquery.ready get run immediately, and so applying the dropdown behavior to specific elements before defining the causes breakage.


[comment]: a0c3250b97bd74a542c6b3dd555197097935e590

[2016-12-18 20:48:14] Jacob Thornton made changes to /docs/javascript.html:  add note about making sure to include boostrap-twipsy before popover script


[comment]: 0a6d8c30db0600ab8d33e14ead0ff120cd03ac9d

[2016-12-18 20:48:24] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/index.html, /lib/mixins.less, /lib/patterns.less:  adding button groups and toolbars like a boss


[comment]: f919f6f94f3e8405d7653a5f16f8b3d587c47f4c

[2016-12-18 20:48:34] Mark Otto made changes to /bootstrap.css, /bootstrap.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/forms.less, /lib/mixins.less, /lib/reset.less, /lib/type.less, /lib/variables.less:  huge update to forms, docs the new forms, added a new link js example to tabs/pills, add some new mixins


[comment]: 68605bdd51760a929cc661607f06f479c53b0bee

[2016-12-18 20:48:46] Jacob Thornton made changes to /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js:  add semicolon to end of file when i think about better solution...


[comment]: 597590c15ddb324ea9eed28d5d54be020c4f1a2b

[2016-12-18 20:49:29] Mark Otto made changes to /docs/index.html:  add active class back to tabs


[comment]: 1d50fa77e43be353d522c19a5b955b7819388fca

[0000-00-00 00:00:00] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/ico/bootstrap-apple-114x114.png, /docs/assets/ico/bootstrap-apple-57x57.png, /docs/assets/ico/bootstrap-apple-72x72.png, /docs/assets/ico/favicon.ico, /docs/index.html, /lib/reset.less:  adding quick and dirty favicons and touch icons iOS


[comment]: ad87e11f03b4d614a6beea56175289b6a1e576a3

[2016-12-18 20:50:29] Jacob Thornton made changes to /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js:  add version number to js comments


[comment]: 72ce695cfdac130b998a21b42490aad53a91ef8b

[2016-12-18 20:50:40] Mark Otto made changes to /docs/index.html:  add links


[comment]: 86bb0733a25e55b0ad940465bf0c90253b9e58d5

[2016-12-18 20:51:01] Sam Soffes made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/js/application.js, /docs/assets/js/jquery/jquery.tipsy.js, /docs/index.html, /docs/javascript.html, /examples/container-app.html, /examples/fluid.html, /examples/hero.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/index.html, /js/tests/unit/bootstrap-alerts.js, /js/tests/unit/bootstrap-dropdown.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-popover.js, /js/tests/unit/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-tabs.js, /js/tests/unit/bootstrap-twipsy.js, /js/tests/vendor/qunit.css, /js/tests/vendor/qunit.js, /lib/bootstrap.less, /lib/forms.less, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less, /lib/tables.less, /lib/theme.less, /lib/type.less, /Makefile, /README.md:  Add pretty code coloring to readme


[comment]: a5964b07b14f77795925112bf4f94ad78b51d251

[2016-12-18 20:51:32] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/patterns.less:  add static sizes images so tooltips get right size on load


[comment]: d0f7637a7d472dd8431b6b61376515bf852edaf8

[2016-12-18 20:51:33] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/index.html, /lib/patterns.less:  adding more media sizes


[comment]: 265511774715b8cbe7cbabb9b2a1bf2f27c28c1e

[2016-12-18 20:51:35] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/index.html, /lib/patterns.less:  add some notes on installing from command line and from makefile


[comment]: 40693f261838136499b11c728e5389815e3ee322

[2016-12-18 20:51:38] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/js/application-scrollspy.js, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-scrollspy.js, /lib/patterns.less:  adding media grid styles


[comment]: 7e5b304dbfd8f5413db0bbe557b8e3d9a81b09c4

[2016-12-18 20:51:42] Jacob Thornton made changes to /js/bootstrap-alerts.js, /js/bootstrap-dropdown.js, /js/bootstrap-modal.js, /js/bootstrap-popover.js, /js/bootstrap-scrollspy.js, /js/bootstrap-tabs.js, /js/bootstrap-twipsy.js:  add liscense to js files


[comment]: 64176caa972fdf925fe244cdbf1d53d82da592f4

[2016-12-18 20:51:44] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application-scrollspy.js, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /js/bootstrap-modal.js, /js/bootstrap-scrollspy.js, /js/tests/unit/bootstrap-modal.js, /js/tests/unit/bootstrap-scrollspy.js, /lib/forms.less, /lib/scaffolding.less, /lib/type.less:  add bootstrap-scrollspy


[comment]: 536fe2c7437969ec64c14d6d790c5e7c684a6ccc

[2016-12-18 20:51:46] Mark Otto made changes to /docs/index.html, /docs/javascript.html:  add footer to js docs


[comment]: 8130b113bb03aa134be3f977d493a3bed9bb1d3d

[2016-12-18 20:51:47] Mark Otto made changes to /docs/index.html:  add stubbed out table how to compile less


[comment]: 00b7dff3595d340be61894a0674800f8ed02b4ab

[2016-12-18 20:51:49] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/index.html, /docs/javascript.html, /js/bootstrap-modal.js, /lib/forms.less, /lib/patterns.less, /lib/scaffolding.less, /lib/type.less:  overhaul docs CSS since it was scalable, converted docs mastheads and footers to classes and HTML5 elements, add masthead to js docs page but make it slate so it looks cool and stands out


[comment]: a71d5d8e991eee4073d3312743778b1991cfb650

[2016-12-18 20:51:50] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/index.html, /docs/javascript.html, /js/bootstrap-modal.js, /lib/patterns.less:  add the dhg flavor back


[comment]: 99ede580cf85611bf446abd46fa1ad4daf850a59

[2016-12-18 20:51:59] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /docs/javascript.html, /examples/fluid.html, /js/bootstrap-alerts.js, /js/bootstrap-modal.js, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less, /lib/type.less:  adding code and .label sections to type section


[comment]: a8d447582741486e66a6a073015a9e9bd431af29

[0000-00-00 00:00:00] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /lib/patterns.less:  adds twipsy js to regular index positioning


[comment]: 5f65df9e2db7c16c3c64930331a467e18501e20c

[2016-12-18 20:52:03] Jacob Thornton made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/javascript.html, /js/bootstrap-alerts.js, /js/bootstrap-modal.js, /lib/patterns.less:  add some more events to alerts and modal and update docs


[comment]: 0b43bc9bb9266fa8e8d830b82ede20fb3a939acd

[2016-12-18 20:52:21] Mark Otto made changes to /docs/index.html:  adding docs customizing the grid


[comment]: dad058326e5aca45161887c246861e64d7192dca

[2016-12-18 20:52:30] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/patterns.less:  add version


[comment]: 53135839f549a3278e39f912283b48180a2b6c8c

[2016-12-18 20:52:32] Mark Otto made changes to /docs/assets/css/docs.css, /docs/index.html:  adding nested columns to the grid section


[comment]: ba08055a7be248582ce6b5ba00bf04f5c821bcdd

[2016-12-18 20:52:39] Mark Otto made changes to /bootstrap-1.3.0.css, /bootstrap-1.3.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application-scrollspy.js, /docs/assets/js/application.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-scrollspy.js, /docs/assets/js/bootstrap-tabs.js, /docs/index.html, /docs/javascript.html, /lib/patterns.less, /lib/tables.less, /lib/type.less:  update the modals and alert-messages to use the same .close styles, save some positioning the modal after knocking down the modal padding


[comment]: 1af96b9a58b0bbd27a705000ed1ce68b5af04b7f

[2016-12-18 20:52:51] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/index.html, /examples/container-app.html, /lib/patterns.less:  what up breadcrumbs, we added you


[comment]: d640c3b14b78bd17407ba123cbc718a6e34bb5d5

[2016-12-18 20:52:56] Mark Otto made changes to /docs/assets/css/docs.css, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/js/bootstrap-alerts.js, /docs/assets/js/bootstrap-dropdown.js, /docs/assets/js/bootstrap-modal.js, /docs/assets/js/bootstrap-popover.js, /docs/assets/js/bootstrap-twipsy.js, /docs/index.html, /docs/javascript.html, /examples/assets/css/bootstrap-js.css, /examples/assets/js/bootstrap-alerts.js, /examples/assets/js/bootstrap-dropdown.js, /examples/assets/js/bootstrap-modal.js, /examples/assets/js/bootstrap-popover.js, /examples/assets/js/bootstrap-twipsy.js, /examples/assets/js/google-code-prettify/prettify.css, /examples/assets/js/google-code-prettify/prettify.js, /examples/container-app.html, /examples/javascript.html:  update diagrams to use smaller border radius, add new container-app example


[comment]: dfbb5919532b1dbe1868aadac6e2e95286cad969

[2016-12-18 20:53:02] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/assets/css/docs.css, /docs/assets/img/example-diagram-01.png, /docs/assets/img/example-diagram-02.png, /docs/assets/img/example-diagram-03.png, /docs/assets/js/jquery/jquery.tipsy.js, /docs/index.html, /examples/assets/css/bootstrap-js.css, /examples/assets/js/bootstrap-alerts.js, /examples/assets/js/bootstrap-dropdown.js, /examples/assets/js/bootstrap-modal.js, /examples/assets/js/bootstrap-popover.js, /examples/assets/js/bootstrap-twipsy.js, /examples/assets/js/google-code-prettify/prettify.css, /examples/assets/js/google-code-prettify/prettify.js, /examples/fluid.html, /examples/hero.html, /examples/javascript.html, /lib/bootstrap.less, /lib/forms.less, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less, /lib/theme.less, /Makefile:  addng docs the themes stuff and examples


[comment]: bfa5ce70d490a82007c0f4b67ddacc2efba2b34b

[2016-12-18 20:53:12] Mark Otto made changes to /docs/index.html:  updated address examples


[comment]: df8eccbfe13a8c6d08a57dc939dff03c41721b6c

[2016-12-18 20:53:13] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/index.html, /examples/javascript.html, /lib/patterns.less:  adding support and example ul block-messages


[comment]: 2883888a57492aa080c4202bdb90fd2606b05365

[2016-12-18 20:53:16] Jacob Thornton made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/index.html, /examples/fluid.html, /examples/hero.html, /examples/javascript.html, /lib/forms.less, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less:  adds small js section to docs index


[comment]: 168551cd4f2139bbd050864c4231baa7e7b796dc

[2016-12-18 20:53:18] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /examples/fluid.html, /lib/patterns.less:  adding link support to regular text the topbar


[comment]: 4dbd2334bd8156b7621e11c19a411db1308821d8

[2016-12-18 20:53:19] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /examples/fluid.html, /examples/hero.html, /lib/patterns.less, /lib/scaffolding.less:  updated hero example, added fluid example, resolved issue with tabs and fluid nav


[comment]: cb244d5d51f910ac891f4a3a4691cd0740dc8307

[2016-12-18 20:53:37] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/assets/css/docs.css, /lib/patterns.less, /lib/preboot.less:  fix docs.css spacing, add gradient support ie9 back


[comment]: a4dc2c8955e0db79cc800f38d949db0ba0e7ba9a

[2016-12-18 20:53:49] Mark Otto made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /examples/hero.html, /lib/adaptive.less, /lib/bootstrap.less, /lib/forms.less, /lib/patterns.less, /lib/preboot.less, /lib/reset.less, /lib/scaffolding.less, /Makefile, /README.md:  merge master after merging a pull request, add comment


[comment]: db830140eea8e38c09cb80ff970f197b7ea1a11a

[2016-12-18 20:54:04] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /lib/patterns.less:  add old dropdown support to tabs dropdowns


[comment]: fa94b264fa9b552427a349235e176543af4be6d1

[2016-12-18 20:54:09] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /lib/patterns.less:  add temp second topbar to nav section, fix it


[comment]: 2a5d829c4a09f82aa9ce4ab8db2025aec91c120b

[2016-12-18 20:54:10] Jacob Thornton made changes to /docs/assets/css/docs.css:  add doc styles back to topbar-inner


[comment]: 479e0ccd6bd4c32c2445e0cb6291c17c5aa4f7a2

[2016-12-18 20:54:18] Mark Otto made changes to /bootstrap-1.2.0.css, /bootstrap-1.2.0.min.css, /docs/index.html, /lib/patterns.less, /lib/scaffolding.less:  add backwards compatability dropdowns topbar


[comment]: 7070d44aed65344ed52ffbf2a3a9c1ce91c69035

[0000-00-00 00:00:00] Mark Otto made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /docs/index.html, /lib/scaffolding.less:  adding more grid docs


[comment]: c26350470921f1e57636f30f992947be6b41060c

[2016-12-18 20:55:20] Jacob Thornton made changes to /examples/assets/js/google-code-prettify/prettify.css, /examples/assets/js/google-code-prettify/prettify.js, /examples/bootstrap-js.html, /examples/javascript.html:  add google code prettify


[comment]: ed96f181c89a4bb152d58b5c9753ee5aedbd8c4b

[2016-12-18 20:55:21] Jacob Thornton made changes to /docs/assets/css/docs.css, /docs/assets/js/jquery/jquery.tipsy.js, /examples/assets/css/bootstrap-js.css, /examples/assets/js/bootstrap-dropdown.js, /examples/bootstrap-js.html:  add topbar dropdown js


[comment]: 2ee7c206924ac616eeb9ae3d6eb6811a818af015

[2016-12-18 20:55:27] Jacob Thornton made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /docs/assets/js/application.js, /docs/index.html, /examples/assets/js/bootstrap-alerts.js, /examples/assets/js/bootstrap-modal.js, /examples/assets/js/bootstrap-popover.js, /examples/assets/js/bootstrap-twipsy.js, /examples/bootstrap-js.html, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less:  adds popover js


[comment]: 11721f376d9bdb019f31d3bbb273160d45ff1266

[2016-12-18 20:55:32] Jacob Thornton made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /examples/assets/js/bootstrap-alerts.js, /examples/assets/js/bootstrap-modal.js, /examples/assets/js/bootstrap-twipsy.js, /examples/bootstrap-js.html, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less, /README.md:  add boostrap-twipsy and bootstrap-alerts


[comment]: 4f67e135dc2a8ad7a7b3d8946cc7a857a34881a0

[2016-12-18 20:55:43] Mark Otto made changes to /bootstrap-1.1.1.css, /bootstrap-1.1.1.min.css, /docs/assets/js/application.js, /docs/index.html, /lib/patterns.less, /lib/scaffolding.less:  adding dropdowns to tabs by refactoring the shizzzz out of them


[comment]: 74a18b341c8e071437de9e1e8ba5e1e56531b93c

[2016-12-18 20:56:01] Mark Otto made changes to /docs/index.html:  updated le docs to include note about topbar and padding on box


[comment]: 8368cfd523fab964ebd3132e29332b4680cedba5

[2016-12-18 20:56:21] Jacob Thornton made changes to /bootstrap-1.1.0.css, /docs/assets/img/browsers.png, /docs/index.html:  add opera to browser support


[comment]: 0739583a46833b4813524e69726f79fe1b009542

[2016-12-18 20:56:22] Jacob Thornton made changes to /bootstrap-1.1.0.css, /bootstrap-1.1.0.min.css, /lib/preboot.less, /lib/scaffolding.less:  optimize btn outputted code + line-height: normal firefox with adjusted padding


[comment]: 70bac36a2233d7f12a9901994238943d4ea50977

[2016-12-18 20:56:25] David Haywood Smith made changes to /docs/index.html:  Fixed empty fields on select labels Also added id fields to selects where needed


[comment]: 0bfce13983ada3029d98916b01703d5c0cef2104

[2016-12-18 20:56:26] Jacob Thornton made changes to /bootstrap-1.1.0.css, /bootstrap-1.1.0.min.css, /docs/index.html, /lib/scaffolding.less:  add delete button + give .btn cursor:pointer


[comment]: d324a242685b433cdb48279235a7837c816052fe

[2016-12-18 20:56:34] Mark Otto made changes to /bootstrap-1.1.0.css, /bootstrap-1.1.0.min.css, /lib/patterns.less, /templates/default.html:  adding first template to the repo a generic website page


[comment]: 0df17f06d8cb94ccee42cd5c8536965c2df7e643

[2016-12-18 20:57:11] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /lib/forms.less:  re-add div to error class


[comment]: 96af4f6acfcfb731d9772643fa8ef43ac514b02d

[2016-12-18 20:57:49] Jacob Thornton made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /lib/preboot.less, /lib/scaffolding.less:  add shadows ie buttons


[comment]: 612e5c3c9e9c4ead98ebbb52db8cebeee082289b

[2016-12-18 20:58:10] Jacob Thornton made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /lib/patterns.less:  add


[comment]: 72899a4ee8f9c3b75ba5e015d6c88f5154705c62

[2016-12-18 20:58:34] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/css/docs.css, /docs/assets/img/browsers.png, /docs/index.html, /lib/patterns.less, /lib/preboot.less, /lib/scaffolding.less, /lib/type.less:  updated docs to fix inconsistent display of code elements, update scaffolding to fix padding issue on fluid containers, add placeholder hero unit patterns future use, continue to refactor some rgba to hex values


[comment]: 261a473a72b321b827e3e4cf55167a761af1916b

[2016-12-18 20:58:40] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/img/browsers.png, /docs/index.html, /lib/type.less:  adding more details on browser support, adding snippet of about text, changed p tags to have half the bottom marg


[comment]: 0af179fdf6c5f190d263bfe455be9e830e63a485

[2016-12-18 20:58:59] Mark Otto made changes to /docs/index.html:  Oops, adding rel=stylesheet back to docs page


[comment]: e8c3b4e5c7d77b23ed6b105629f782f2e8c9318e

[0000-00-00 00:00:00] Mark Otto made changes to /docs/index.html:  update docs correct usage of address, emphasis, and more


[comment]: 19bbc01f2e5ecd4a5c9b3e695b6996dab3c03eac

[2016-12-18 20:59:02] Jacob Thornton made changes to /docs/index.html, /lib/preboot.less:  add rel=stylesheet to doc text


[comment]: 36b41f2e7a47bb2b7ffdf5bdb2d965ee73d35255

[2016-12-18 20:59:04] Divya Manian made changes to /lib/preboot.less:  adding o/ms gradient and unprefixed one


[comment]: 6d57f8a3db2620bb4e3f668dbf9c524ee11e83b9

[2016-12-18 20:59:12] Jacob Thornton made changes to /README.md:  add google group


[comment]: f53ddcc6fe1ff95d74e87bc2dcb754a96108789f

[2016-12-18 20:59:24] Jacob Thornton made changes to /README.md:  add link to docs


[comment]: 7ecfc99a1422e87c8295bae2494da0b59bc5af55

[2016-12-18 20:59:25] Jacob Thornton made changes to /.DS_Store, /.gitignore, /docs/.DS_Store, /docs/assets/.DS_Store:  remove ds_store add an ugly gitignore file. boo.


[comment]: a480e0f3f354fe997616890fe8ac8a9b424501ea

[2016-12-18 20:59:29] Jacob Thornton made changes to /README.md:  add github links


[comment]: ff694b3522d99974e9f13b6a7c2af915e5b3f1ac

[2016-12-18 20:59:42] Jacob Thornton made changes to /bootstrap-1.0.0.css:  add build note back


[comment]: 088bfcc13a1f85557d12553a7942e3284c6ceae5

[2016-12-18 20:59:45] Jacob Thornton made changes to /bootstrap-1.0.0.css, /lib/bootstrap.less, /Makefile:  add formal checks to makefile to make sure people have neccessary software installed add date to built file!


[comment]: 52dfbe65006e1be7df88d1c1d39dc151ebc672aa

[2016-12-18 20:59:46] Jacob Thornton made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /lib/forms.less, /lib/patterns.less, /Makefile:  add make watch to auto watch less files - change patterns.less to use opacity method


[comment]: cbf69199599af69222f23ce2418f991c3a25d73b

[2016-12-18 20:59:51] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /lib/patterns.less:  drop padding on twipsies


[comment]: 26f9e8c4e8580c2d41f31a4fb504ee8c0fdeb145

[2016-12-18 20:59:55] Jacob Thornton made changes to /docs/index.html:  add text to p tag doi


[comment]: 8245a7087eac2e0725f2546d7bac9e68de94f58e

[2016-12-18 20:59:57] Jacob Thornton made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/js/application.js, /docs/index.html, /lib/patterns.less:  add twipsies...


[comment]: 291c1acd38875e8c9f96851974e584a53e9b1cb3

[2016-12-18 21:00:02] Jacob Thornton made changes to /docs/index.html:  Add new Tweet -


[comment]: 68cfc85dea562008fce12c7e62c7c4feaa81b310

[2016-12-18 21:00:10] Jacob Thornton made changes to /docs/assets/css/docs.css, /docs/assets/img/baseline-10px.png, /docs/assets/img/blueprint-icon.png, /docs/assets/img/grid-20px.png, /docs/assets/img/grid-940px.png, /docs/assets/js/google-code-prettify/lang-apollo.js, /docs/assets/js/google-code-prettify/lang-clj.js, /docs/assets/js/google-code-prettify/lang-css.js, /docs/assets/js/google-code-prettify/lang-go.js, /docs/assets/js/google-code-prettify/lang-hs.js, /docs/assets/js/google-code-prettify/lang-lisp.js, /docs/assets/js/google-code-prettify/lang-lua.js, /docs/assets/js/google-code-prettify/lang-ml.js, /docs/assets/js/google-code-prettify/lang-n.js, /docs/assets/js/google-code-prettify/lang-proto.js, /docs/assets/js/google-code-prettify/lang-scala.js, /docs/assets/js/google-code-prettify/lang-sql.js, /docs/assets/js/google-code-prettify/lang-tex.js, /docs/assets/js/google-code-prettify/lang-vb.js, /docs/assets/js/google-code-prettify/lang-vhdl.js, /docs/assets/js/google-code-prettify/lang-wiki.js, /docs/assets/js/google-code-prettify/lang-xq.js, /docs/assets/js/google-code-prettify/lang-yaml.js, /docs/assets/js/google-code-prettify/prettify.css:  add line number flag to stuff


[comment]: 588b2da937dd5c34766863fba3a9daaf2276d900

[2016-12-18 21:00:30] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/css/docs.css, /docs/assets/js/application.js, /docs/index.html, /lib/bootstrap.less, /lib/forms.less, /lib/scaffolding.less:  updated docs, fixed language, added copy-code js selecting text on focus


[comment]: ced32d5ceb28b9a69e5acce2218b17e0efcf7685

[2016-12-18 21:00:33] Mark Otto made changes to /docs/assets/css/docs.css, /docs/index.html:  adding note the masthead about less.js and browser support


[comment]: b11784fec036e09e523df4a96b571071af88446a

[2016-12-18 21:00:54] Mark Otto made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /docs/assets/css/docs.css, /docs/index.html, /lib/bootstrap.less, /lib/preboot.less:  adding attribution footer, link up names, clean up button styles


[comment]: af95f5ce52546e94f988fbeb683ddaecbd3994f5

[2016-12-18 21:01:05] Jacob Thornton made changes to /Makefile:  add watchr command prostyle developmentttt


[comment]: 471563eb819092894d9c89683c1159612cecaffb

[2016-12-18 21:01:12] Jacob Thornton made changes to /bootstrap-1.0.0.css, /bootstrap-1.0.0.min.css, /bootstrap.css, /docs/index.html, /Makefile:  + add a make file which auto builds the bootstrap dist files + rebuild dist files + update index.html to point to bootstrap-1.0.0.css


[comment]: 0a627019a53e20851c34b69f6c131afcca371d82

[2016-12-18 21:01:27] Jacob Thornton made changes to /LICENSE, /README.md:  add to readme + add license


[comment]: bb8ebe2312e4424a4e40974f0f21dd008064f736

[2016-12-18 21:01:39] Mark Otto made changes to /img/dropdown-arrow.gif, /img/grid-20px.png, /index.html, /less/baseline.css, /less/docs.less, /less/patterns.less:  More subtle grid pattern, adding dropdown arrow, adding dropdown arrow styles to the topbar


