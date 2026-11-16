<!-- generated from docs/manual/archive/linux/sudo.md by scripts/wiki_sync.py; do not edit here -->

# Sudo

**Sudo** is the linux command that allows users to perform [su](Archive-Linux#su#su) commands.

## Sudoers list

Only registered users in */etc/sudoers* can **sudo**.

Here's a sample snippet from a sudoers file:

```
# User privilege specification
root    ALL=(ALL) ALL
guillaume       ALL = NOPASSWD : ALL
```

## Examples

```
> sudo cat /etc/fstab
```

shows the permanently [mounted](Archive-Linux-Mount) partitions.

## External References

- [Wikipedia sudo](http://en.wikipedia.org/wiki/Sudo)
- [sudoers](http://www.gratisoft.us/sudo/sample.sudoers)

