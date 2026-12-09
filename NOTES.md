# Part 1 -- `sleep_ms`

Consistently ~30mA.

# Part 2 -- FreeRTOS + thread

Consistently ~35mA. 1 thread ~= 5mA.

# Part 3 -- busyloop, no thread

Consistently ~21mA. Much more stable.

# Part 4 -- GPIO interrupt

1kHz ~ 18mA, 100kHz ~ 20mA, 1mHz ~ 21mA.

# Part 5 -- sleeping

Consistently 18.5-18.7mA.

# Part 6 -- dormant

Consistently stays at .66mA after going into dormant state.

