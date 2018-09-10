# How to Start/Stop Devilbox
## Start
Run `docker-compose up` in the devilbox directory
## Stop
Hit `ctrl-c` in the terminal window that you ran `docker-compose up` in.

# Common Errors
## Error starting userland proxy: Bind for 0.0.0.0:80: unexpected error
(Seen on macOS)

This happened when macOS's native apache server was running, which was already listening on 127.0.0.1 so no other program could. Just stop it using `sudo apachectl stop` (you will be prompted for a password, just enter it).

If you see this error and are _not_ running apache, then something else on your system is listening to 127.0.0.1. Just stop that and you should be good to go.