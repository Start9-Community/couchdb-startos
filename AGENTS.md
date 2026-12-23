# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Never write `local.ini` wholesale.** It is the last file in CouchDB's config chain, so CouchDB persists the hashed admin password, the server `uuid` and the cookie `secret` there; regenerating it re-rolls all three. Package-owned settings go in `00-startos.ini`, which must keep sorting before it.
