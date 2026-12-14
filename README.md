# be.tonn.www

Placeholder for <https://www.tonn.be>, served by GitHub Pages from `main`.
`tonn.be` redirects to `www.tonn.be`.

## DNS at GoDaddy

In GoDaddy, open the DNS page for `tonn.be`:

1. Delete the parking records: any existing `A`/`AAAA` on `@` and the `CNAME` on `www`,
   plus any domain forwarding. Leave `NS`, `SOA` and any mail records (`MX`, `TXT`) alone.
2. Import [`godaddy-zone.txt`](godaddy-zone.txt) as a zone file, or add the records by hand:

| Type  | Name | Value                 | TTL    |
|-------|------|-----------------------|--------|
| A     | @    | `185.199.108.153`     | 1 hour |
| A     | @    | `185.199.109.153`     | 1 hour |
| A     | @    | `185.199.110.153`     | 1 hour |
| A     | @    | `185.199.111.153`     | 1 hour |
| AAAA  | @    | `2606:50c0:8000::153` | 1 hour |
| AAAA  | @    | `2606:50c0:8001::153` | 1 hour |
| AAAA  | @    | `2606:50c0:8002::153` | 1 hour |
| AAAA  | @    | `2606:50c0:8003::153` | 1 hour |
| CNAME | www  | `00001100.github.io`  | 1 hour |

3. Check with `dig +short www.tonn.be`.
4. Once GitHub has issued the certificate, turn on *Enforce HTTPS* under Settings → Pages.
