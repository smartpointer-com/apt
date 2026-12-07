# apt repository of SmartPointer AG

The apt repository of
[wealthdb](https://github.com/smartpointer-com/wealthdb), for Ubuntu
22.04, 24.04 and 26.04 on x86-64. GitHub Pages serves it at
https://apt.smartpointer.com.

## Install wealthdb

```sh
sudo wget -qO /etc/apt/sources.list.d/wealthdb.sources \
    https://apt.smartpointer.com/wealthdb.sources
sudo apt update
sudo apt install wealthdb
wealthdb config
```

The first command saves `wealthdb.sources`. It names this repository
and holds the key that signs its index. apt installs a package from
here only when that key signs it. From then on, `sudo apt upgrade`
brings each new release of wealthdb.

`wealthdb config` asks a few questions and names the next command at
each step.

The key is [wealthdb.asc](wealthdb.asc). To see its fingerprint:

```sh
gpg --show-keys wealthdb.asc
```

## What this repository holds

- `dists/stable/` is the index. `InRelease` is signed with the key of
  `wealthdb.asc`. It names each `Packages` file by its sha256, and a
  `Packages` file names each package by its sha256.
- The index lists the newest three releases of wealthdb.
- The packages are not in git. Each one is the `.deb` file of a
  wealthdb release. On each push, the Pages workflow checks the index's
  signature, downloads each package from its release, and refuses one
  whose size or sha256 differs from the index.

## How this repository is kept

- Only the maintainer can change it. Each change to the main branch is
  a signed commit, and its history cannot be rewritten.
- Two workflows run here: the Pages build, and GitHub's code scanning
  of this repository's code. The Pages build reads this repository and
  wealthdb's releases, and writes to Pages only. No workflow, token or
  key may write to the repository.
- `dists/`, `.github/workflows/pages.yml` and `apt.py` are written by
  wealthdb's release walk (`shared/release/release.sh` and
  `shared/apt/` in the wealthdb repository). A change to them starts
  there.
- Only the public half of the key is here. The secret key never leaves
  the maintainer's computer.

To report a security problem, see [SECURITY.md](SECURITY.md).
