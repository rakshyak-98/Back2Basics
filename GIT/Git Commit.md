```bash
git log --follow --oneline -- <file path>; # show which commits include a given file
git log --diff-filter=D --oneline -- <file path> 
git log --diff-filter=A --oneline -- <file path>
git log --all -- path/to/file # Search across all branch

git log -S 'your_code_here' --all --oneline -- path/to/file

# view code hunk commits
git log -S 'func calculateTotal' --all --oneline -- <file path> 

# view commit author name
git log --all --format="%H | %an | %s" -G 'your_code_pattern' -- path/to/file

git log --author=<author-name> --diff-filter=A --name-status
```

### Commit parent
parent: A commit stores a pointer to the commit that came right before it. That pointer is the **parent** Following the pointers back gives you to history.

> [!INFO]
> This is why git log shows history. It starts at HEAD, prints it, goes to its parent, prints that, and so on.
- Local commits that aren't pushed are the commits you reach from `HEAD` by following parents until you hit `origin/main`.

```bash
git rev-parse <commit>^@; #show parent hash
```

```bash
git cat-file -p <commit>;
```

```txt
tree 6ffa950317c38b35cb71c99b4c27fa839d131255
parent 8da97ca672515eb1be618e1a1af1fae9564624ca
```
- **tree** the project's folder and file contents at that moment

**Merge commit have 2 parent pointers**

### Commit Tree
tree: A commit doesn't store changes. It stores a full snapshot of your project at the moment. The **tree** is that snapshot, a record of the folder structure and file contents
- A tree is a folder. It lists names pointing to files **blob** or sub-trees.
- A blob is the content of one file.
- Unchanged files aren't copied again. The new tree just pionts to the same blob as before, so snapshots are cheap.


## Author based filters
```bash
git log <branch-name> --format="%h %an" | sort -u
git log --author=<author-name>;
```

- ZIP the files as they exist int that commit
```bash
git archive --format=zip --output=departure-date-extension-fix.zip b7f790c \
  src/modules/pms/reservation-modification/room-move/room-move.service.ts \
  src/modules/pms/reservation-modification/room-type-modify/room-type-modify.service.ts \
  src/modules/pms/reservation-modification/stay-modify/stay-modify.service.ts
```

### interactive patch mode

```bash
git add -p <file>;

git add -p; ## Entire repo
git reset -p; # Unstage hunks
```

```text
Stage this hunk [y,n,q,a,d,s,e,?]?
- `y` → stage this hunk
- `n` → skip
- `a` → stage this + all remaining
- `d` → skip this + all remaining
- `q` → quit

### Hunk manipulation (important)

- `s` → split hunk into smaller parts
- `e` → manually edit patch (fine-grained control)

```
