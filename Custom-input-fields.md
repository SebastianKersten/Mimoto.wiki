```
<div {{ Mimoto.field() }}>
    <input type="text" {{ Mimoto.input() }} value="{{ Mimoto.value() }}">
    <span {{ Mimoto.error() }}></span>
</div>
```

If present, the error-`span` will be used to show the error message in case the field didn't validate.
Also a modifier will be set on the field to show a `pending`, `success` or `error` state which can be used to change the visual state of your fields. These modifiers are `Mimoto_input_pending`, `Mimoto_input_success` or `Mimoto_input_error`.


# Adding logic
To add control to your custom input element you can write custom extensions for them.

On document load, add the following :
```
Mimoto.configureInput('your_input_name', InputClass);
```

A basic custom input field extension looks as follows:
```
module.exports = function(elFormField, fBroadcast, elInput) {

    // start
    this.__construct(elFormField, fBroadcast, elInput);
};

module.exports.prototype = {

    // dom
    _elFormField: null,
    _fBroadcast: null,
    _elInput: null,

    /**
     * Constructor
     */
    __construct: function(elFormField, fBroadcast, elInput|aInputElements)
    {
        // store
        this._elFormField = elFormField;
        this._fBroadcast = fBroadcast;
        this._elInput = aInputElements;

        // configure
        this._elInput.addEventListener('input', function(e) { this._fBroadcast(); }.bind(this));
        this._elInput.addEventListener('change', function(e) { this._fBroadcast(); }.bind(this));
    },

    getValue: function()
    {
        return this._elInput.value;
    },

    setValue: function(value)
    {
        this._elInput.value = value;
    }

}

```