HAA V12 Merlin has some breaking changes from v12 Peregrine. These changes are mainly about GPIO definitions, meaning that scripts must be adapted to be compatible with new version.

# GPIO Configuration

Before, GPIOs configurations were taken directly from different parts of the script. Configurations about INPUT, OUTPUT, OPENDRAIN, PULL-UP, PWM, initial state, etc. Now, there is an unique section to do this, avoiding duplicity and confusions.

Since v12, GPIO declarations must be in an array `"io":[...]` into configuration `"c":{...}` section.

See [GPIOs Configuration](GPIOs-Configuration) details.

## Binary Outputs

Declarations of type `"r":[{...}]` into actions, that set a GPIO LOW or HIGH, to activate a relay, or a LED, for example, uses GPIO that must be declared into `"io":[...]` as Output.

### Example 1:

`"r":[{"g":12}]` will need the following declaration into `"io"`:

```json
"io":[
  [ [ 12 ], 0, 2 ]
]
```

### Example 2:

`"r":[{"g":12},{"g":13,"v":1}]` will need the following declaration into `"io"`. Note that GPIOs `12` and `13` has same configuration:

```json
"io":[
  [ [ 12, 13 ], 0, 2 ]
]
```

### Example 1:

`"r":[{"g":5,"n":1}]` and other action with `"r":[{"g":4,"v":1}]` will need the following declaration into `"io"` and `"n":1` used to set GPIO 5 to HIGH must be removed, because initial state now is declared in `"io"`:

```json
"io":[
  [ [ 5 ], 0, 2, 1 ],
  [ [ 4 ], 0, 2 ]
]
```

## Binary Inputs

## Buttons/Switches

