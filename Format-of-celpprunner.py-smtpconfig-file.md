[smtp]: https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol

The `--smtpconfig` parameter of [celpprunner.py](celpprunner.py) expects a file with the following format:

```Bash
[smtp]

host = <SMTP HOST>
port = <SMTP PORT>
user = <USERNAME>
password = <PASSWORD>
from_address = <FROM ADDRESS>
replyto_address = <REPLYTO_ADDRESS>
```

* **\<SMTP HOST\>**

   [SMTP][smtp] host server.

* **\<SMTP PORT\>**

   [SMTP][smtp] port, default is 25.

* **\<USERNAME\>**

   Username for authentication with [SMTP][smtp] server.

* **\<PASSWORD\>**

   Password for authentication with [SMTP][smtp] server.

* **\<FROM ADDRESS\>**

   When sending emails, set this as the from email address.

* **\<REPLYTO ADDRESS\>**

   When sending emails, set this as the replyto email address.

**Example:**

```Bash
[smtp]

host = smtp.foo.com
port = 1234
user = bob
password = somepass
from_address = no-reply@foo.com
replyto_address = reply@foo.com
```

**NOTE:** More information about this can be found by running `celpprunner.py --help`