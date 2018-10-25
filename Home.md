This was forked from https://github.com/WPPlugins/bwp-google-xml-sitemaps (obviously) which is actually a mirror of the official svn repo for WordPress.org plugins.  I needed to add a `composer.json` in order to get it to install as a private repo using composer.

The official github repo for the google-xml-sitemaps plugin appears to be https://github.com/OddOneOut/bwp-google-xml-sitemaps, but notice that it out of date ([1.4.0](https://github.com/OddOneOut/bwp-google-xml-sitemaps/blob/master/bwp-simple-gxs.php) while [1.4.1](http://betterwp.net/wordpress-plugins/google-xml-sitemaps/)  is available).  I logged an [issue](https://github.com/OddOneOut/bwp-google-xml-sitemaps/issues/51) about it.

## Research Notes ##

- google-sitemap-generator
    - https://www.arnebrachhold.de/projects/wordpress-plugins/google-xml-sitemaps-generator/
    - Single sitemap file per page-type, too large, times out
- wordpress-seo
    - https://yoa.st/1y6, https://kb.yoast.com/kb/enable-xml-sitemaps-in-the-wordpress-seo-plugin/
    - Initially fast, but seems to generate only 10% of site (2908 sitemaps x 1000 URLs / sitemap ~= 3M URLs?)
    - Overall still very slow
- google-sitemap-plugin
    - https://wordpress.org/plugins/google-sitemap-plugin/
    - Chokes
