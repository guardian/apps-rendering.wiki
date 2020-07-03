# Mapi <-> apps-rendering thrift communication

Within this communication we have a 2 way communication channel.

First the MAPI has a thrift file which defines the keys and the values expected to for an article.
However it also includes other information as well as the content and bakes it into the code base.
Thrift generates a variety of code as needed (Scala, TS etc)

EXAMPLE itemResponse
```
var ItemResponseSerde = /** @class */ (function () {
    function ItemResponseSerde() {
    }
    ItemResponseSerde.read = function (protocol) {
        var _a, _b, _c, _d, _e, _f, _g, _h;
        protocol.readStructBegin();
```

Mapi ---> apps-rendering:
A Payload is sent as Thrift, in the form of BLOB containing data values which were stripped from the CAPI. 
Mapi has a sort of in built compiler which can structure and read/write thrift data.
apps-rendering is then able to access the the data given this and then produce the relevant HTML, CSS and JS as necessary.

apps-rendering ---> Mapi:
HTML, CSS and JS is sent in rendered form back to Mapi
Mapi can then pass this onto the client to the Webview

