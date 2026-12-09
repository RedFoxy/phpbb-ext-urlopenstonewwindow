# URL tags open in a new window

phpBB 3.1+ extension that makes links posted with `[url][/url]` open in a new window or tab.

<a href="https://paypal.me/redfoxydarrest" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

It adds a small jQuery snippet to the end of every page that sets `target="_blank"` on post links (the `.postlink` class). Nothing changes in the database or in the posts themselves.

## Install

1. Copy the `redfoxy` folder into your board's `ext/` folder, so you end up with `ext/redfoxy/urlopenstonewwindow/`.
2. In the Administration Control Panel go to **Customise → Manage extensions** and enable **URL tags opens in a new window**.
3. If links still open in the same window, purge the cache from the ACP's General tab.

To remove it, disable the extension and delete its data from the same page, then delete the folder.

## License

GPL-2.0, see [license.txt](redfoxy/urlopenstonewwindow/license.txt).
