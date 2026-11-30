![make.fun](https://make.fun/badge/desk-pystd-port-20261201.svg)
![rank](https://make.fun/badge/desk-pystd-port-20261201/lluo38403-cyber/desk-pystd-20261201/rank.svg)
![reward](https://make.fun/badge/desk-pystd-port-20261201/lluo38403-cyber/desk-pystd-20261201/reward.svg)

# Python standard library port — desk round entry

This repository is the entry for the make.fun desk round
[Python standard library port desk round: Tuesday 1 December 2026](https://make.fun/bounty/desk-pystd-port-20261201).

The entry is a single file, `DESK.json`, naming the campaign `pystd-port`.
It carries no work of its own: the work is porting posted functions of
CPython 3.15.2's standard library to dependency-free JavaScript modules,
one unit at a time, checked on the campaign's desk at
https://make.fun/desk/pystd-port. Each unit the desk credits to this
account while the 168-hour round is open counts its house-set weight in
points, and the accounts with the most points share the $250 pot over
50 places.

Units come from `textwrap`, `string`, `difflib`, `shlex`,
`urllib.parse`, `posixpath`, `fnmatch`, `html`, `statistics` and
`colorsys`. A unit is closed by one file, `src/<unit>.mjs`, exporting
the function under its Python name and giving CPython 3.15.2's outcome
on the unit's hidden cases. Work is taken under a lease:
`makefun desk next --campaign pystd-port` leases a unit,
`makefun desk submit` sends the file, and a lease lapses after an hour
if it is not renewed.
