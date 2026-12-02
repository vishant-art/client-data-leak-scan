# client-data-leak-scan

Scan files, diffs and commit messages for client names, ids, tokens, emails, phone numbers and home paths before a push. Includes a script that fails when it finds any.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/client-data-leak-scan ~/.claude/skills/client-data-leak-scan
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3.8 or newer (standard library only).
- `git` if you use `--git-log` or `--git-diff`.
- Your own private terms file (client, staff, competitor and campaign names), kept outside the repo.

## First run

```bash
cd ~/.claude/skills/client-data-leak-scan
python3 scripts/leak_scan.py --list-rules
python3 scripts/leak_scan.py examples --terms examples/private-terms.example.txt
```

The first lists the built-in patterns. The second ends with "FAIL: 11 hit(s) in 2 text file(s)" and exits with code 1, because the example terms file matches itself. That is the trap the skill warns about: keep the real terms file out of the folder you scan. Then copy the example to your home folder, fill in your own names, and run `python3 scripts/leak_scan.py <your repo> --terms ~/private-terms.txt --git-log`. In Claude Code, say "scan this repo for client data before I push".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

- `examples/`: sample data to try the scripts on.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
