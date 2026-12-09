# Course 3a · Materials edition 0.1

Use the **Download verification card** in your Course 3a book. The package contains three fictional practice images. Use a private staging folder outside Git.

1. Fetch only `SETUP.md`, `release.json`, and `materials.zip.age` from `course-03a/0.1` at the full release commit on the card. Compare all three SHA-256 values with the card before using these instructions or decrypting. Stop if any file or expected value is missing or different.
2. Read the verified `release.json`. Confirm the edition, folder, archive filename, byte count and SHA-256 match the archive and the book. Use a verified copy of age for your Mac. If you need it, download the official archive for your Mac and compare its SHA-256 below before extracting it in staging. You can run age there without a system installation.
3. Run age with `--decrypt --output materials.zip materials.zip.age` in staging. Enter the passphrase from the book directly in age’s hidden prompt. Keep it out of chat, shell commands, environment variables, and project notes.
4. Compare the SHA-256 of the decrypted ZIP with `decrypted_zip_sha256` in the verified manifest. Before extracting, require exactly the three regular files named in `files`, with each filename appearing once. Stop on any extra file, link, unexpected path, byte count, or checksum. Extract into a new private staging folder and verify every file against the manifest.
5. Copy the three verified files into **Course 3a Contact Files** outside Git. Keep any existing file if it is an exact match. If a file at the destination differs, stop and show the difference so the learner can preserve their copy. Report which three images verified before continuing Lesson 1.

| Mac | Official age 1.3.2 archive | SHA-256 |
| --- | --- | --- |
| Apple silicon Mac | [darwin-arm64.tar.gz](https://github.com/FiloSottile/age/releases/download/v1.3.2/age-v1.3.2-darwin-arm64.tar.gz) | `e2020b073c44f692685a24d6abc378817eb81ffaaf49fd0531ef8565f767f2f5` |
| Intel Mac | [darwin-amd64.tar.gz](https://github.com/FiloSottile/age/releases/download/v1.3.2/age-v1.3.2-darwin-amd64.tar.gz) | `1d1e4bc66e1427edad7739ae7616157de0e79db8b6d2a1497d7d9925fb06a539` |
