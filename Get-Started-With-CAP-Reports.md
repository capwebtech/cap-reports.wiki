Add the following to your theme's functions.php if you have CSS that adds support for additional styling of reports...

    add_theme_support('cap-reports');

There are a few assumptions made about themes.

1. Themes are written properly among many things this means... you use **<?php body_class(); ?>** in your <body> tag. We require this because we use body.single-reports for many of the CSS declarations to scope them.
2. You have the latest [Advanced Custom Fields Pro](http://www.advancedcustomfields.com/pro/) active. 