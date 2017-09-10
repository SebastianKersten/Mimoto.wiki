```
<div {{ Mimoto.field() }}>
    <input type="text" {{ Mimoto.input() }} value="{{ Mimoto.value() }}">
    <span {{ Mimoto.error() }}></span>
</div>
```

If present, the error-`span` will be used to show the error message in case the field didn't validate.
Also a modifier will be set on the field to show a `pending`, `success` or `error` state which can be used to change the visual state of your fields. These modifiers are `Mimoto_input_pending`, `Mimoto_input_success` or `Mimoto_input_error`.