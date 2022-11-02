Feel free to use this code as a starting point to integrate a custom inventory database with Wordpress-Woocommerce. This code is definitely not a plug-and-play solution, and will take significant development work to integrate into your own solution.

However, it should give you a good running start.

This solution is written in Python and uses the py.subproces package to carry commands to the wp-wc cli. The dataloader can be configured to handle different locations for the wordpress db, client db and dataloader software. In other words each of these components may live at the same location or different locations.

Opting to use the wordpress-cli is a way of overcoming the mystery of how wordpress-woocommerce handles and stores data, which is confusing to say the least.

The software relies heavily on ssh and an ssh config file is necessary to make this solution run.
