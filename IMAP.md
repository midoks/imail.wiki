# IMAP CMD
```
xx@xx ~ % telnet 127.0.0.1 143
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
* OK [CAPABILITY IMAP4 IMAP4rev1 ID AUTH=PLAIN AUTH=LOGIN AUTH=XOAUTH2 NAMESPACE] imail ready
B CAPABILITY
* OK Coremail System IMap Server Ready(imail)
* CAPABILITY IMAP4rev1 XLIST SPECIAL-USE ID LITERAL+ STARTTLS XAPPLEPUSHSERVICE UIDPLUS X-CM-EXT-1
B OK CAPABILITY completed
C ID ("name" "com.tencent.foxmail" "version" "1.5.2.94526" "vendor" "Tencent Limited" "contact" "foxmail@foxmail.com")
* ID NIL
C OK ID completed
D LOGIN 627293072@qq "xxxxx" 
```

### LIST
```
a list "" *
* LIST (\NoSelect \HasChildren) "/" "&UXZO1mWHTvZZOQ-"
* LIST (\HasNoChildren) "/" "INBOX"
* LIST (\HasNoChildren) "/" "Sent Messages"
* LIST (\HasNoChildren) "/" "Drafts"
* LIST (\HasNoChildren) "/" "Deleted Messages"
* LIST (\HasNoChildren) "/" "Junk"
a OK LIST completed
```