# AGENTS.md — onmykey/pay-onmykey-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-onmykey-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/onmykey.com/pay-onmykey-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
