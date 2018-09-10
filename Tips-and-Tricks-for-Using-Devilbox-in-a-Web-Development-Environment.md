# Common Errors
## Error starting userland proxy: Bind for 0.0.0.0:80: unexpected error
(Seen on macOS)

This happened when macOS's native apache server was running, which was already listening on 127.0.0.1 so no other program could. Just stop it using `sudo apachectl stop` (you will be prompted for a password, just enter it).