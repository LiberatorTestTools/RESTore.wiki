RESTore is based on work done on RestAssured.NET, itself based on the Java tool RestAssured. This version has been continued and enhanced by the Liberator Test Tools team. It is a [fluent](https://en.wikipedia.org/wiki/Fluent_interface) domain specific language, built to resemble the cucumber syntax, which can be used to test HTTP communications.

```
new RESTore().Given()
```

A request begins with a new instance of RESTore. From this, we have a single call which is to a `Given` method, which will allow access to the basic settings of the call under tests.

A name can be applied to the test and can be used to report on the test in the console or output file
```
.Name("name of test")
```
The addition of a proxy, if required to access the endpoint, can be set to use the current AD user o, the test can pass a specific username and password to the proxy server:

```
.Proxy("https://address.of.proxy.server")
.Proxy("https://address.of.proxy.server", username, password)
```
The user can set the base URL and the port for the request:
```
.Host("http://address.of.host")
.Port(portnumber)
```

… to be completed today (23/02/2019)