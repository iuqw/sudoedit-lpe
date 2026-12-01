# sudoedit dot-dot local root

A local privilege escalation in sudoedit on Debian 13 and upstream sudo
1.9.17p2. A local user can write a root-owned sudoers file and get root.

## Requirements

The attacker needs a local account and a sudoedit rule that matches a path
prefix, for example:

```
lpe ALL=(ALL) NOPASSWD: sudoedit ^/srv/edit/.*$
```

The directory in the rule must exist and be root owned, for example:

```
mkdir -p /srv/edit
chmod 755 /srv/edit
```

The rule must let the user run sudoedit on that prefix. The exploit does not
need a password for sudoedit.

## The bug

sudoedit checks the path string the user typed against the sudoers pattern.
It does not resolve `..` before that check. The editor and the copy back do
resolve it.

So this path matches the rule:

```
/srv/edit/../../../etc/sudoers.d/zz-pwn
```

because it starts with `/srv/edit/`. The file that is actually opened is:

```
/etc/sudoers.d/zz-pwn
```

The editor runs as root, so it can write there.

sudo master fixed this by resolving paths that contain `..` before policy
matching. Debian 13 sudo 1.9.16p2-3+deb13u5 and the upstream 1.9.17p2 tag do
not have that fix.

## Affected

- Debian 13, sudo 1.9.16p2-3+deb13u5
- upstream sudo 1.9.17p2

Fixed on sudo master and in RHEL sudo 1.9.17-5.p2 and later.

## Usage

Run as the unprivileged user. Pass the allowed prefix if it is not
`/srv/edit`:

```bash
./poc.sh /srv/edit
```

The script creates a random sudoers file, checks that it got root, and
removes the file again.

## Fix

Resolve the user path before comparing it to the sudoers pattern. Do not rely
on the raw path string. Keep sudoedit rules narrow.
