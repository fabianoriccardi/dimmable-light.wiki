On this page, I report details on specific architectures.

## AVR
Timer 1 is default timer, but you can select 2-5 (if available on your specific MCU model). In *hw_timer_avr.cpp* you can find:

	#define TIMER_ID 1

Please note that timer 0 and 2 are only 8-bit, hence some adjacent delays (especially in the middle of semi-period) may be visible or too coarse for your application. I suggest selecting a 16-bit timer.

## SAMD
Timer 3 is the default, but you can select 4-7 (if available on your specific MCU model). In *hw_timer_samd.cpp* you can find:

	#define TIMER_ID 3

I wouldn't encourage the usage of timer 0, 1, 2 because they are *Timer/Counter for Control Applications* (TCC). These are special timers that can be programmed to accomplish tasks entirely in hardware.

## ESP8266
This is the most limiting board I had found: it has only 2 timers and the first is dedicated to HAL/OS API, and it is mainly used by wifi routines. Developers can freely access only to timer 1, multiplexing it between different purposes (Tone, PWM, etc...).

## ESP32
ESP32 has 4 64-bit timers and timer 0 is the default. In *hw_timer_esp32.cpp* you can find:

    #define TIMER_ID 0