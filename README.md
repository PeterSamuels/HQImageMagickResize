MediaWiki extension designed for [Megami Tensei Wiki](https://megatenwiki.com/wiki/Main_Page) that resizes PNG and JPEG images using `-resize` instead of `-thumbnail` due to the aforementioned wiki's frequent uploads of files with printer dots, which are horrible with `-thumbnail`.


There are two branches: `REL1_43` for MediaWiki 1.43 through 1.45 (may work on older versions than 1.43 but not tested), and `REL1_46` for MediaWiki 1.46 and 1.47. The `master` branch matches 1.46+.

To install, use `git clone --branch REL1_43 https://github.com/PeterSamuels/HQImageMagickResize.git` or `git clone --branch REL1_46 https://github.com/PeterSamuels/HQImageMagickResize.git` in your extensions folder, and then add `wfLoadExtension( 'HQImageMagickResize' );` to your LocalSettings.php.
