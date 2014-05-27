# How to get Kippo listening on port 22

# Making kippo reachable through port 22

## Port forwarding

Done by your router or locally with iptables. Might write details here later.

## Running on port 22

If running on Windows, port 22 is usually free and it's ok to run kippo on that port.

On linux, port 22 is restricted for root only, except if you do this (quote from #twisted):

`<ivan> at least on linux, setcap 'cap_net_bind_service=+ep' /path/to/program`