# Reversible archive — 2027-01-01

Archive branch only. Default branch unchanged.

Original: `.cursor/rules/s-execution.mdc`
Archived copy: `.archive/agent-tools/2027-01-01/.cursor/rules/s-execution.mdc`
Git blob SHA: `fc6fef1ede3664a44915a14fcc6a64117fc9513c`
Base commit: `dfb318bd78a754605dfecc251eb23785a3c69270`

Reason: Cursor-specific editor instruction, not a product runtime dependency. The owner asked to reduce tool-specific auxiliary files; source inspection found no references to the exact Cursor rule in the active four workflow files, package.json, vercel.json, README.md or .Rules. AGENTS.md remains intact. Original bytes and Git history are retained; no test or deployment executed. Restore by moving the archived copy to its original path on the desired branch, preserving blob SHA.
