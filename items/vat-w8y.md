---
id: vat-w8y
---

problem: `vat sync` writes the item file and `backlog.md` before `.used-ids`. If the `.used-ids` write fails, it exits 2 with the first two already changed. A second, successful `vat sync` does not add the missing ID to `.used-ids`, so that ID could be issued again once the task is done.
in a nested-repo backlog: step 4 of the skill's claim loop stops on a non-zero exit without cleaning up. The tree stays dirty, so later commands fall back to local-only edits and claims stop being pushed.
reproduce: `chmod 444 backlog/.used-ids`, add a bullet with a note, run `vat sync`, restore the permission, run `vat sync` again.
suggested fix: make the binary's writes all-or-nothing, have `vat sync` add IDs missing from `.used-ids`, and have the skill's loop restore the fresh state before it stops on an error.
source: code review of https://github.com/jmbeach/gbiv/pull/68
