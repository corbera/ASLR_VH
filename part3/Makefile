CC := gcc
AS := as
LD := ld
OBJCOPY := objcopy

TARGET := part3 gadgets.gold

DEPS := ../inc/lab.h Makefile

ASFLAGS :=
CFLAGS := -I../inc -g -O0 -fno-stack-protector

.PHONY: all clean

all: $(TARGET)

clean:
	rm -rf build $(TARGET)

part3: build/part3.o build/main.o
	@echo " LD    $<"
	@mkdir -p build
	@$(CC) -o $@ build/main.o build/part3.o

build/part3.o: part3.c $(DEPS)
	@echo " CC    $<"
	@mkdir -p build
	@$(CC) -c $< $(CFLAGS) -o $@

build/main.o: main.c $(DEPS) gadgets.gold
	@echo " CC    $<"
	@mkdir -p build
	@$(CC) -c $< $(CFLAGS) -o $@

gadgets.gold: gadgets.o
	@echo " OBJC  $<"
	@$(OBJCOPY) -O binary $< $@
