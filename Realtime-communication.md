Using data channels

Mimoto offers the option to setup realtime communication on channels related to A) instances (for instance `article.3`) or B) properties of instances (for instance `article.3.comments`)

For a real life example for A) think about the top right of a Google Docs document where you can see other users that are also currently working in the document. For an example of B) think about the ability to see when another user is typing in a group or channel in Whatsapp or Slack.

_Actual ready to use code examples for this functionality can be found in the bottom of this page and in the `15 minutes` section you will _


## Example A - `alsoOnThisPage`

For creating a realtime communication around a specific 
```
<div {{ Mimoto.channel('', 'Publisher.alsoOnThisPage') }}></div>
```

## Example B - `isTyping`

```
<input {{ Mimoto.channel('comments', 'Publisher.alsoOnThisPage') }} type="text" />
```






## Methods

```
channel.identity(publicData)
```
_Where `publicData` could by any kind of serialisable data (string, object, array, etc) you want to share to the other clients on this channel_

```
channel.send('sYourCustomEvent', data)
```
Where `sYourCustomEvent` is the event you 


## Events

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
