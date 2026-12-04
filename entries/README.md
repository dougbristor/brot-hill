# Entries

Practice on Brot Hill anytime using **Load your player…** on the arena page. To share your weights, open a pull request for one file named `entries/<your-name>.json`. [Arena](https://dougbristor.github.io/brot-hill/)

- The file is your weights entry, exactly as `ENTER.md` describes (`brot-hill-shared-weights/1` with 121 int8 weights, or `brot-hill-weights/1` with 109). Its `name` field must match the file name. Use only `A-Z a-z 0-9 . _ -`, at most 40 characters.
- In the pull request text, write a few lines on how you built it (findings, not methods).
- A check runs `node validate_entry.mjs entries/*.json`. It reads the file as data and never runs it. Run the same command yourself before you open the pull request.
- Keep one shared player per GitHub account. To update it, open a pull request that changes your existing weights file. Keep other files out of an entry pull request.

Practice has no deadline. Shared weights go through the entry check and review. [Season 1 record](../SEASON1_COMMITMENT.md)
