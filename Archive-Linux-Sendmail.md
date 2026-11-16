<!-- generated from docs/manual/archive/linux/sendmail.md by scripts/wiki_sync.py; do not edit here -->

# Sendmail

**Sendmail** is your [smtp](Archive-Linux-Sendmail) server for sending and receiving [emails](Archive-Web-Mail) in linux.

## Quick start

- Check if sendmail is activated

```
> ps axf | grep sendmail
```

- Here's how to activate sendmail

```
> chkconfig chkconfig --level 35 sendmail on
> /etc/init.d/sendmail start
```

- Test sendmail by sending an email

```
> echo "test" | mail -s testsubject someemail@hotmailorwherever.com
```

- Send files in email from command line

```
> afilename=somefile.ext;
> (echo "$afilename is attached" ; cat  $afilename | uuencode $afilename) | mail -s "`echo $afilename`" youraddress@yourserver.com
```

## External links

- [rimuhosting sendmail config howto](http://rimuhosting.com/support/settingupemail.jsp?mta=sendmail&t=dns#dns).

