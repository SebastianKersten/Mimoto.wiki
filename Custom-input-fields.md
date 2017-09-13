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
    __construct: function(elFormField, fBroadcast, elInput)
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

## Note on the API of this class
The type of the third parameter of a custom inputs on initialisation can be either a reference to a single input element (as tagged with `Mimoto.input()`) or an array containing multiple references to the `Mimoto.input()` tagged elements). In practice most fields will have either on or multiple input elements, but rarely this number is changing. And even since most of the time your custom input field will only contain one input element, it felt annoying to always have to get that first one with aInputElements[0] in the case the function always gets an array containing the input elements.

So these two initialisations can occur:
```
// one input element
module.exports = function(elFormField, fBroadcast, elInput)

// multiple input elements
module.exports = function(elFormField, fBroadcast, aInputElements)
```