# COM-PORT nur unter Windows zu setzen, unter Linux wird dieser automatisch ausgewählt
AVRDUDE_PORT = com3

TARGET = CrazyCarMain

SRC = $(TARGET).c pwm.c adc.c zyklus.c global.c uart.c df.c EinAusgabeUSB.c myFunktions.c cc-lib.c

# Check if we are on Windows or not and define variables
ifeq ($(OS),Windows_NT)
  BAUDRATE = 19200
  AVRDUDE_PROGRAMMER = avr910
else
  BAUDRATE = 19200
  AVRDUDE_PROGRAMMER = stk500v1
  AVRDUDE_PORT := $(shell ../.vscode/find_serial_port.sh)

endif

# Include Makefile that works on both Windows and Linux
include Makefile.mk