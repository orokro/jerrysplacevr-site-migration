# jerrysplacevr.com (static)

Static port of the old PHP site from the 2023 Linode backup
(`Z:\Old Linode\Old Backups\gmiller.net_backup_2023\www\jerrysplacevr.com\public_html`).

- `index.html`: same markup and `style.css` as before, PHP removed.
- `dl_vive.html`, `dl_cv1.html`, `dl_dk2.html`, `dl_dk1.html`: one page per headset,
  replacing `dl.php?platform=...`. Only the working MediaFire mirror is kept.
- Comments: the old Commentics 2 comments are baked into `index.html` as static HTML
  (taken from the live page in Dec 2026: 73 approved comments incl. replies; there was no
  `JerrysComments` dump in the backup). The add-comment form, sort menu, reply/permalink/flag
  buttons and the database are gone; like/dislike counts stay as plain text.
  Paging (the same 2 pages as before) and "Read More" are a small inline script.
- `vendor/commentics/`: Commentics 2 stylesheet plus the few images it still uses.
- Piwik (stats.gmiller.net) and the old Google Analytics (UA-, shut down by Google) were removed.
- Not carried over: `.htpasswd`, `_.htaccess`, `comments/` app and config, `old/`,
  `index.php_old`, `not_yet.php` (unlinked), `IMG_9713.MOV`, `assets/` (v1.0 zips, unlinked),
  `js/jquery.js` (no longer needed).

## Download mirrors

Only the MediaFire links are kept (checked working Dec 2026). The other mirrors from `dl.php`
were dead and removed: Torrent (kat.cr, parked domain), File Dropper (service gone),
Jumpshare and 4shared (404), Mega (files blocked).

## Deploy

Copy this folder's contents (including `.htaccess`) to the new Apache docroot, e.g.
`/var/www/jerrysplacevr.com/public_html`, with a vhost for
`jerrysplacevr.com` and `www.jerrysplacevr.com`, then:

    sudo certbot --apache -d jerrysplacevr.com -d www.jerrysplacevr.com

To preview locally, serve the folder (e.g. `python -m http.server`) instead of opening
index.html as a file: YouTube embeds refuse to play from file:// pages.

README.md doesn't need to go to the server.
