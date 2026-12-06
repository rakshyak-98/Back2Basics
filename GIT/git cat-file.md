reads raw objects from the object database. It's the low-level inspection tool, so it tells you what Git actually stored, not what porcelain commands present.

```bash
git cat-file -t <sha|ref> #type: blob, tree, commit, tag
git cat-file -p <commit hash>;
```