# IP2Proxy for Matomo

IP2Proxy for Matomo adds a proxy report to your Matomo visitor log. It detects whether a visiting IP address belongs to a proxy, VPN, TOR exit node, public relay, hosting range or compromised device, and reports the details behind it.

Requires Matomo 5.x.

## What you get

A **Proxy Details** report under **Visitors** lists, for each recent visitor:

- IP address
- whether the IP is a proxy
- proxy type, such as VPN, TOR, DCH, PUB, WEB or SES
- country, region and city
- ISP, domain and ASN
- usage type and security threat flag
- last visit time, visitor type, visit count, visit duration, referrer and device

Subscribed users can also get the report by email once a day.

It runs in two setups:

- Matomo installed on its own.
- Matomo for WordPress, where the plugin is a WordPress plugin.

## Requirements

- Matomo 5.x (standalone) or the Matomo Analytics plugin for WordPress 4.x and later.
- PHP 7.2.5 or later.
- An IP2Proxy BIN database, or an IP2Location.io API key.

Download the database from https://lite.ip2location.com/ip2proxy-lite (free) or https://www.ip2location.com/database/ip2proxy (commercial). The web service option uses the IP2Location.io API.

## Installation

### Matomo (standalone)

1. Log in to Matomo as a superuser.
2. Go to **System → Plugins → Install new plugins** (Marketplace).
3. Search for **IP2Proxy**, then install and activate it.
4. Continue with the configuration steps below.

To install from a file, extract the archive into the `plugins` directory so the path reads `plugins/IP2Proxy`, then activate it under **System → Plugins**.

### Matomo for WordPress

1. Install and activate the **Matomo Analytics** plugin first.
2. In WordPress, upload the IP2Proxy archive under **Plugins → Add New → Upload Plugin** and activate it, or copy the folder to `wp-content/plugins/IP2Proxy` and activate it.
3. The plugin registers itself with Matomo.

The folder must be named `IP2Proxy`, because Matomo takes the plugin name from the directory name.

## Configuration

Open the settings page:

- Standalone: **System → General Settings → IP2Proxy**.
- Matomo for WordPress: open `https://YOUR-SITE/wp-content/plugins/matomo/app/index.php?module=CoreAdminHome&action=generalSettings` while logged in as a WordPress administrator.

| Setting | What it does |
| --- | --- |
| **IP2Proxy BIN Database** | Absolute path to the BIN file or to the directory that holds it. Defaults: `misc` in a standalone install, `wp-content/uploads/matomo/misc` under WordPress. |
| **Download Token** | Token from the IP2Location download section. Only needed for automatic database updates. |
| **Database Code** | Package to download, for example `PX1LITEBIN` for the free IPv4 database. Only needed for automatic database updates. |
| **Database Update Frequency** | **Off**, **Daily**, **Weekly** or **Monthly**. Defaults to Off. |
| **API Key (ip2location.io)** | Enables web service lookups when no BIN file is configured. Leave both the database path and this key empty to turn the report off. |

If both a BIN path and an API key are set, the plugin uses the BIN database.

## The Proxy Details report

Open a site's **Visitors → Proxy Details**. The report follows the usual time range and segment selection and lists up to 200 recent visitors per page.

Rows describe each visitor's latest visit. Use the segment and date filters to narrow the list.

## Daily email reports

Users can subscribe to a daily email listing the previous day's proxy details.

1. Go to **Personal → Settings → IP2Proxy**.
2. Tick **Subscribe to the email reports** and save.

The plugin sends the report to subscribed users who have at least view access to the site: users, admins and superusers. Each site produces its own report.

Set up the Matomo cron job or WP-Cron if you want these emails, because scheduled tasks send them.

## Automatic database updates

With a download token and database code saved, the plugin registers a task at the chosen frequency. It compares the remote build size with the last downloaded one and downloads only when something changed. If the local BIN file has disappeared, it downloads again even when the remote size is unchanged.

To run the update by hand:

```
./console core:run-scheduled-tasks --force "Piwik\Plugins\IP2Proxy\Tasks.downloadBinDatabase"
```

WordPress has no console command. Trigger scheduled tasks through WP-Cron or the Matomo system report page.

## Uploading the BIN file manually

You can skip the download feature and copy the BIN file yourself.

Standalone installations expect it in `misc` under the Matomo root, for example `/var/www/html/misc`.

Matomo for WordPress expects `wp-content/uploads/matomo/misc`, or any absolute path you enter in the **IP2Proxy BIN Database** setting.

Use the IPv4 BIN file for IPv4-only lookups. Use the IPv6 BIN file if you need both IPv4 and IPv6.

## Troubleshooting

**The Proxy Details report is empty.** Check that the BIN path points to an existing file, or that an API key is set. The report returns no rows when neither is configured.

**The report shows N/A in many columns.** The free LITE database covers fewer fields than the commercial editions. Fields the database does not support are shown as N/A.

**No email reports arrive.** Confirm users subscribed under Personal → Settings → IP2Proxy, and that scheduled tasks run on your installation.

**Automatic updates do nothing.** Confirm the token and database code are saved and the update frequency is not Off. If the vendor reports the same build size as last time and the local file exists, the plugin skips the download by design.

**A new database download left the report empty.** Check the **IP2Proxy BIN Database** setting; a successful download updates it to the new file path automatically.

## License

GPL v3.

## Support

Website: https://www.ip2location.com

Email: support@ip2location.com

Issues: https://github.com/ip2location/ip2proxy-matomo/issues
