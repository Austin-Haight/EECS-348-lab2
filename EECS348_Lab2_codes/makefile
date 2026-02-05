CC=gcc
OBJECTS=main.o isEven.o
CFLAGS=-c
all: prog

prog: $(OBJECTS)
	$(CC) $(OBJECTS) -o prog

%.o: %.c
	$(CC) $(CFLAGS) $<

clean:
	rm -rf *.o
