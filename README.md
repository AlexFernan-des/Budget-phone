# Budget-phone

The phone version of my budget, as a web page: https://alexfernan-des.github.io/Budget-phone/

## In short
- The page asks for a passphrase, then shows the budget figures. Without it, the data cannot be read.
- The Budget app updates it by itself each time it builds the phone page. There is nothing to do here by hand.

## Good to know
- The repository is public, but it holds only the lock page and the encrypted figures.

---

## Reference (for AI agents and developers)

- `index.html`: the lock page. `data.txt`: the phone page encrypted with `openssl` (AES-256-CBC, PBKDF2, 600000 rounds).
- Both are written and pushed by the Budget app (`budget/lock.py`, `budget/publish.py` in the `Budget` repository), as commits named "Update phone page". It fetches and resets to `origin/main` before each push, so other files, such as this README, stay.
- Never edit `index.html` or `data.txt` by hand: the next build replaces them.
