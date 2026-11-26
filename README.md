# Bootstrapping for Ansible

Set up a freshly installed machine with the minimum requirements for further remote configuration with [Ansible](https://www.ansible.com/).
The script will:

- Upgrade packages
- Install OpenSSH and Python
- Set up key-based SSH root login
- Display local IP addresses

## Supported platforms

- OpenBSD
- Arch Linux
- Alpine Linux
- Fedora Linux
- Termux

## Usage

As `root`, run:

```sh
curl -fL https://bootstrap.malte.cz | sh
```

If `curl` is not installed:

```sh
wget -O- https://bootstrap.malte.cz | sh
```

On OpenBSD:

```sh
ftp -o- https://bootstrap.malte.cz | sh
```

## Other users

Assuming your GitHub username is `otto`, authorize root login via SSH with your own keys:

```sh
curl -fL https://bootstrap.malte.cz | sh -s -- otto
```

## Linting

First install [prek](https://github.com/j178/prek), then enable pre-commit hooks with:

```sh
prek install
```

Run all linters on all files:

```sh
prek run -a
```

Run a single linter on staged files:

```sh
prek run typos
prek run pymarkdown
prek run yamllint
prek run shellcheck
```
