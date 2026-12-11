# law/

This folder holds the lab constitution — the standing law that governs the agent(s) operating in this lab.

## The pattern

A lab constitution is a short document of numbered clauses, each one restating a ruling the owner already made, cited to its source. It is:

- **Append-only.** Corrections are appends and superseding entries that name what they replace. Nothing is silently edited and nothing is deleted.
- **Hash-chained.** Each block carries the SHA-256 hash of the block before it. Block 1 carries the hash of the empty string as its predecessor, and its own hash is recorded in the ratification.
- **Ratified by the owner alone.** Drafting a clause is any agent's work. Ratifying it is the owner's alone, and is a judge act outside any loop counter.
- **Placed at a canonical home** outside every agent's own config (here, `law/CONSTITUTION.md` in the lab's home directory, with a git repo keeping its history). The copy in this repo is a snapshot, not the live document.
- **Pointed to, not copied.** Every agent points to the constitution the same way: one identical pointer block placed in that agent's proven first-read file. Agent files carry the pointer only, never the law itself.

## What is in this repo

- `CONSTITUTION.md` — a PLACEHOLDER with 2–3 example clauses, clearly marked as examples. It is not a real constitution. Replace it with your own clauses, each cited to a ruling you actually made, and ratify it yourself before treating it as law.
- `README.md` — this file.

## How to make it yours

1. Write your clauses (numbered, each citing its source ruling).
2. Ratify: place the text byte-exact at your canonical home as Block 1, record its SHA-256 and the empty-string predecessor hash, and commit it in a git repo there.
3. Land the pointer block in each agent's first-read file.
4. Optionally seal the folder append-only at the filesystem level (`chattr +a` on the law files and folder, never on `.git` — that needs your sudo).
5. Amendments append a new block naming the clause superseded; the superseded text is never edited or removed.
