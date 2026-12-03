Git is a content-addressed database of four objects types,
blob, tree, commit, tag (annotated)

The **porcelain** is the interface -- the command typed into the terminal to interact with Git, such as `git add` `git commit`. The **plumbing** is how Git works under the hood the terminal mechanisms and data structures that power these commands. 

The three main areas are where git soter code is :
- the working are (working directory)
- The staging area (index)
- The repository

every object is identified by a hash of its contents (SHA-1 or SHA-256 in newer repos). This is called **contnet-addressable storage**.

**How they connect**
- **Commit history is a DAG.** Each commit points to its parents history.
- **Snapshot-based storage** a commit stores a full snapshot, not a diff. Unchanged files are shared between snapshots because they have the same blob hash.

## Fast-forward rule
GitHub has no true fast-forward only merge button. The closest setting is **Require branches to eb up to date before merging**. It forces each PR to include the latest `main` before it can merge, which keeps history linear and stops two PRs from combining inot something nobody tested.

## How git space in system but keeping full repository
Git uses a mechanism called **Content-Addressable Storage (CAS)** combined with object deduplication. *The fundamental idea is that Git stores objects based on thier content, not their filenames or directory locations.*
- this means idential ontent can be referenced multiple times without storing multiple copies of the underlying Git object.