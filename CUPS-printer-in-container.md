# Container access to CUPS printer server on host

 - Check output of `lpstat -H`. It should point to a socket, normally `/run/cups/cups.sock`.
 - Share CUPS socket with container: `--volume /run/cups/cups.sock:/run/cups/cups.sock`
 - Set environment variable `CUPS_SERVER` with: `--env CUPS_SERVER=/run/cups/cups.sock`
 - The docker image needs package `libcups` or `libcups2`.

x11docker provides CUPS printer sharing with option `--printer`.