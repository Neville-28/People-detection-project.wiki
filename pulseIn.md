``
pulseIn
`` is the command that used used for reading a pulse on a pin. 

If the value is HIGH, ``
pulseIn()
`` waits for the pin to go HIGH then waits for the pin to go LOW and stops timing.

## Syntax
``
pulseIn(pin, value);
``

``
pin:
`` the number of pin on the Arduino aboard.

``
value:
`` type of pulse to read: either HIGH or LOW.

## Returns

The length of the pulse(in microseconds) or 0.


