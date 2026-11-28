# DVB-T multi-bit DAC experiment: helper programs (build on the Pi).
SRC := ../../src
PIOLIB := $(SRC)/vendor/piolib
CFLAGS += -O2 -g -std=gnu11 -Wall -Wextra -pthread -I$(SRC) -I$(PIOLIB)/include
LDLIBS += -lm -pthread

all: quant dacplay ppplay captest ytest

quant: quant.c
	$(CC) $(CFLAGS) -o $@ $< $(LDLIBS)

dacplay: dacplay.c $(SRC)/pio_out.c $(PIOLIB)/piolib.c $(PIOLIB)/pio_rp1.c $(PIOLIB)/library_piochips.c
	$(CC) $(CFLAGS) -DLIBRARY_BUILD=1 -o $@ $^ $(LDLIBS)

ppplay: ppplay.c $(PIOLIB)/piolib.c $(PIOLIB)/pio_rp1.c $(PIOLIB)/library_piochips.c
	$(CC) $(CFLAGS) -DLIBRARY_BUILD=1 -o $@ $^ $(LDLIBS)

captest: captest.c $(PIOLIB)/piolib.c $(PIOLIB)/pio_rp1.c $(PIOLIB)/library_piochips.c
	$(CC) $(CFLAGS) -DLIBRARY_BUILD=1 -o $@ $^ $(LDLIBS)

ytest: ytest.c $(PIOLIB)/piolib.c $(PIOLIB)/pio_rp1.c $(PIOLIB)/library_piochips.c
	$(CC) $(CFLAGS) -DLIBRARY_BUILD=1 -o $@ $^ $(LDLIBS)

clean:
	rm -f quant dacplay ppplay captest ytest

.PHONY: all clean
