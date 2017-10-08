Using data channels

```
channel.onConnected = function() {

            Mimoto.log('onSelfConnected');

        }.bind(this);

        channel.onOtherConnected = function(clientId) {

            Mimoto.log('onOtherConnected ' + clientId);

        }.bind(this);

        channel.onOtherDisconnected = function(clientId) {

            Mimoto.log('onOtherDisconnected ' + clientId);

        }.bind(this);
```
