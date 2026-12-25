# koli
Private build from 3X-UI 3.13.0, GPLv3. Full source and changes are in koli-source.tar.gz. Docker extracts the source automatically. Run these commands in the repository root on a Linux Docker host.

```sh
sha256sum -c SHA256SUMS
docker build -t koli:local .
docker run -d --name koli --restart unless-stopped -p 127.0.0.1:2053:2053 -v koli-data:/etc/x-ui -e XUI_ENABLE_FAIL2BAN=false koli:local
docker logs koli
docker exec koli /app/x-ui setting -show
```
Keep first-run credentials private. This publishes only the local panel. To review individual files, extract the archive into an empty directory. See README.koli.fa.md for Compose instructions after extraction.
