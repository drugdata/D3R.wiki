[rest]: https://en.wikipedia.org/wiki/Representational_state_transfer
[1.11.0]: https://github.com/drugdata/D3R/releases/tag/v1.11.0

The `--websiteserviceconfig` parameter (added in [1.11.0][1.11.0]) of [celpprunner.py](celpprunner.py) expects a file with the following format:

```Bash
[websiteservice]

url =  <REST SERVICE URL>
apikey = <API KEY>
basicauth_user = <HTTP BASIC AUTH USERNAME - OPTIONAL>
basicauth_password = <HTTP BASIC AUTH PASSWORD - OPTIONAL>
source = <ENVIRONMENT>
portal_name = <PORTAL NAME>
timeout = <TIMEOUT>
```
* **\<REST SERVICE URL\>**

   xxx
   
* **\<API KEY\>**

   xxx

* **\<HTTP BASIC AUTH USERNAME - OPTIONAL\>**

   xxx

* **\<HTTP BASIC AUTH PASSWORD - OPTIONAL\>**

   xxx

* **\<ENVIRONMENT\>**

   xxx

* **\<PORTAL NAME\>**

   xxx

* **\<TIMEOUT\>**

   xxx

**Example:**

```Bash
[websiteservice]

url =  https://blah.com/api/1/d3r/celpp
apikey = asdlkjas
basicauth_user = joe
basicauth_password = secret123
source = dev
portal_name = d3r
timeout = 5
```

**NOTE:** More information about this can be found by running `celpprunner.py --help`