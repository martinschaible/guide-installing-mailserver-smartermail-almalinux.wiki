I assume you've already installed an **AlmaLinux 10** image on a VM from your provider. So your server is ready for the first steps.

My mail server runs with four cores and 8 GB of RAM, which is ideal for SmarterMail and Rspamd. The disk is 80 GB in size. The mail domain data is stored on an attached volume.

## Final configuration of AlmaLinux

## Installing tools and dependencies

### Midnight Commander

```
dnf install mc
```

### FastFetch

```
dnf install fastfetch
```

### Htop
```
dnf install htop
```

### Tar
```
dnf install tar
```

### EPEL Repository
The EPEL repository is required for installing additional packages and software. EPEL belongs on every server anyway:

```
dnf install epel-release
dnf config-manager --enable epel
```

The CodeReady Builder (CRB) repository still needs to be deployed:

```
/usr/bin/crb enable
```

Now let’s check if the repositories are really available:

```
dnf repolist
```

Finally, it’s time to update the system. After the update, the downloaded software packages can be deleted from the cache. This saves a bit of storage space.

```
dnf update
dnf clean all
```

## Links
:link: [Midnight Commander](http://midnight-commander.org)<br>
:link: [htop](https://wiki.ubuntuusers.de/htop/)<br>

:link: [EPEL Release](https://docs.fedoraproject.org/en-US/epel/)<br>
