# Mapi <-> apps-rendering thrift communication

Within this relationship we have a 2 way communication channel.

MAPI contains a thrift file which defines the keys and the values expected for an article (to be fetched from CAPI).
However it also includes other information as well as the content and bakes it into the code base.
Thrift generates a variety of code as needed (Scala, TS etc)

Mapi fetches content from CAPI

`import com.gu.contentapi.client.model.v1.ItemResponse`

## Mapi ---> apps-rendering:

* A Payload is sent to apps=rendering as `.thrift`, in the form of BLOB containing data values which were stripped from the CAPI. 
* Mapi has a sort of in built compiler which can deconstruct or read/write thrift data.
* apps-rendering is then able to access the the data given this and then produce the relevant HTML, CSS and JS as necessary.

## apps-rendering ---> Mapi:
HTML, CSS and JS is sent in rendered form back to Mapi
Mapi can then pass this onto the client to the Webview

***
EXAMPLE `apps-rendering/itemResponse.js`
```
var ItemResponseSerde = /** @class */ (function () {
    function ItemResponseSerde() {
    }
    ItemResponseSerde.read = function (protocol) {
        var _a, _b, _c, _d, _e, _f, _g, _h;
        protocol.readStructBegin();
```
In CAPI > https://github.com/guardian/content-api-models/blob/master/models/src/main/thrift/content/v1.thrift
We have:
```
struct ItemResponse {

    1: required string status

    2: required string userTier

    3: optional i32 total
```