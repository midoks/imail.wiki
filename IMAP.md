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
D LOGIN 627293072 "xxxxx" 
```

### SIMPLE CMD
```
C CLOSE
C OK CLOSE Done
------------

G LOGOUT
* BYE LOGOUT received
G OK LOGOUT Completed
------------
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

### SELECT
```
cc select "Sent Messages"
* 4438 EXISTS
* 0 RECENT
* OK [UIDVALIDITY 1393914013] UID validity status
* OK [UIDNEXT 4502] Predicted next UID
* FLAGS (\Answered \Flagged \Deleted \Draft \Seen)
* OK [PERMANENTFLAGS (\* \Answered \Flagged \Deleted \Draft \Seen)] Permanent flags
cc OK [READ-WRITE] SELECT complete
```
### FETCH
```
G FETCH 2 BODY[TEXT]
* 2 FETCH (BODY[TEXT] {853}
This is a multi-part message in MIME format.

------=_NextPart_5D0CE15E_8847F2B0_78A0120B
Content-Type: text/plain;
	charset="utf-8"
Content-Transfer-Encoding: base64

c2QKc2QKcwpk

------=_NextPart_5D0CE15E_8847F2B0_78A0120B
Content-Type: text/html;
	charset="utf-8"
Content-Transfer-Encoding: base64

PGRpdiBzdHlsZT0iZm9udDoxNHB4LzEuNSAnTHVjaWRhIEdyYW5kZScsICflvq7ova/pm4Xp
u5EnO2NvbG9yOiMzMzM7Ij48cCBzdHlsZT0iZm9udDoxMnB4LzEuNSAnLlNGIE5TIFRleHQn
O21hcmdpbjowOyI+PGJyPjwvcD48cCBzdHlsZT0iZm9udDoxMnB4LzEuNSAnLlNGIE5TIFRl
eHQnO21hcmdpbjowOyI+c2Q8L3A+PHAgc3R5bGU9ImZvbnQ6MTJweC8xLjUgJy5TRiBOUyBU
ZXh0JzttYXJnaW46MDsiPnNkPC9wPjxwIHN0eWxlPSJmb250OjEycHgvMS41ICcuU0YgTlMg
VGV4dCc7bWFyZ2luOjA7Ij5zPC9wPjxwIHN0eWxlPSJmb250OjEycHgvMS41ICcuU0YgTlMg
VGV4dCc7bWFyZ2luOjA7Ij5kPC9wPjwvZGl2Pg==

------=_NextPart_5D0CE15E_8847F2B0_78A0120B--
)
G OK FETCH Completed
```