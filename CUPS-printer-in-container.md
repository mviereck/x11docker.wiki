# Container access to CUPS printer server on host

 - Check output of `lpstat -H`. It should point to a socket, normally `/run/cups/cups.sock`.
 - Share CUPS socket with container: `--volume /run/cups/cups.sock:/run/cups/cups.sock`
 - Set environment variable `CUPS_SERVER` with: `--env CUPS_SERVER=/run/cups/cups.sock`

x11docker provides this with option `--printer`.