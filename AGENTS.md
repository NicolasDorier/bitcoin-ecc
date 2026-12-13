# Writing guidelines

- Write for human readers. Use concise, clear language and include only what
  helps the reader understand the topic.
- Use the terminology in [GLOSSARY.md](GLOSSARY.md) consistently. Keep glossary
  entries limited to stable concepts, not disputed labels or policy arguments.
- Keep relevant glossary entries linked to their documentation in `proposals/`;
  update these links when proposal documents are added, moved, or renamed.
- Summarize the essential ideas; link to authoritative primary sources for
  readers who want to dive deeper instead of duplicating their detail.
- Document on-chain sizes using only raw bytes and virtual bytes (vB), labeling
  whether they cover a signature, output, or whole transaction. Apply the witness
  discount only to witness data. If a size is unavailable, say so rather than
  infer it from the other unit without knowing the transaction layout.
- Link GitHub files on the repository's `main` or `master` branch, not a specific
  commit. Record reviewed commits in the document's `**Reviewed:**` metadata.
- Attribute opinions and disputed claims. Distinguish proposals from deployed
  rules and verified facts from unverified claims.
