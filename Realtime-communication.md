Using data channels

```
channel.onConnected = function() {

            Mimoto.log('onSelfConnected');

        }.bind(this);

        channel.onOtherConnected = function(client) {

            Mimoto.log('onOtherConnected');

        }.bind(this);

        channel.onOtherDisconnected = function(client) {

            Mimoto.log('onOtherDisconnected');

        }.bind(this);
```
