Since HAA V12 Merlin, GPIOs behavior must be configured in an array to determine how hardware will work.

This array is declared by the key `"io":[...]` and contains other arrays. Each array is a GPIO declaration.

By default, GPIOs are disabled, but they must be configured as INPUT, OUTPUT, OPEN-DRAIN... with different options, like pull-up resistors, modes, PWM...

Structure of `"io":[...]` array is:

`"io" : [ [ gpio, mode, options... ], [ gpio, mode, options... ], [ gpio, mode, options...], ...]`

