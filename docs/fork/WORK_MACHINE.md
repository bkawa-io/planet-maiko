# Work machine: deploy and update loop

Development happens on the personal machine. The work machine only pulls, runs and tests. All company config and secrets live in `~/.maiko/`, never in this repo.

## First-time setup

```
git clone <this fork> && cd planet-maiko
python3 bootstrap.py     # needs Python 3.10+ and Node 20+
maiko up
```

Then work through the setup wizard and **Settings** to add personal tokens. See `docs/fork/ACCESS.md` for which access paths work without admin approval.

## Updating

```
git pull --ff-only && make install && maiko up
```

(Step F3 replaces this with `make update` and shows the running git SHA in the UI footer.)

## Rules

- Config and secrets live in `~/.maiko/config.yaml`. Don't copy them into the repo or into bug reports.
- To report a problem back to the personal machine, describe it with **invented** names. Paste logs only after scrubbing hostnames, channel names, project keys and emails.
