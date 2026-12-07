# Part 1 -- `sleep_ms`

Consistently ~30mA.

# Part 2 -- FreeRTOS + thread

Consistently ~35mA. 1 thread ~= 5mA.

# Part 3 -- busyloop, no thread

Consistently ~21mA. Much more stable.

