Using data channels

Mimoto offers the option to setup realtime communication on channels related to A) instances (for instance `article.3`) or B) properties of instances (for instance `article.3.comments`)

For a real life example for A) think about the top right of a Google Docs document where you can see other users that are also currently working in the document. For an example of B) think about the ability to see when another user is typing in a group or channel in Whatsapp or Slack.

_Actual ready to use code examples for this functionality can be found in the bottom of this page and in the `15 minutes` section you will _


## Example A - `alsoOnThisPage`

For creating a realtime communication around a specific instance of an entity, like `article.3`, don't define any property name as the first argument.
```
<div {{ Mimoto.channel('', 'Publisher.alsoOnThisPage') }}></div>
```

## Example B - `isTyping`

For creating a realtime communication around a specific property of an instance of an entity, like `article.3.comments`, pass the name of that property.
```
<input {{ Mimoto.channel('comments', 'Publisher.isTyping') }} type="text" />
```

The javascript methods to used in these two examples are set up similar to the following:
```
window.Publisher = {
    alsoOnThisPage: function(channel) { /* do something */ }
    isTyping: function(channel) { /* do something */ }
}

```


# The `channel` object

In the examples above a `channel` object gets passed to your custom Javascript callbacks. Let's zoom in on this, because it's the center of your app's custom realtime communication feature.


## Methods

```
channel.identity(publicData)

In which publicData could be something like:
{
    firstName: Mimoto.user.firstName,
    lastName: Mimoto.user.lastName,
    avatar: Mimoto.user.avatar
}
```
_Where `publicData` could by any kind of serialisable data (string, object, array, etc) you want to share to the other clients on this channel_

```
channel.send('sYourCustomEvent', data)
```
Where `sYourCustomEvent` is the event you 


```
channel.receive('sYourCustomEvent', function(data, clientId) { /* do something */ } )
```

# Events

```
channel.onConnected = function() {
    Mimoto.log('onSelfConnected');
}.bind(this);

channel.onOtherIdentified = function(clientId) {
    Mimoto.log('onOtherIdentified ' + clientId, channel.getUser(clientId));
}.bind(this);


channel.onOtherConnected = function(clientId) {
    Mimoto.log('onOtherConnected ' + clientId);
}.bind(this);

channel.onOtherDisconnected = function(clientId) {
    Mimoto.log('onOtherDisconnected ' + clientId);
}.bind(this);
```

```
onJoined (if (client.isthisMe) ...)
onClientJoined.
onClientLeft.
```