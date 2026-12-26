# GuitarTab AI

A tool that converts video of guitar playing into six-string tablature (tab).

## What is Tablature?

**Tablature** (or "tab") is a form of musical notation indicating instrument fingering rather than pitch. Each line represents a guitar string, and numbers on the lines show which fret to press:

```
e|-------0-----|
B|-----1-------|
G|---2---------|
D|-3-----------|
A|-------------|
E|-------------|
```

## ASCII Tab Output

The project outputs six-string guitar tablature in ASCII format, where each line corresponds to a guitar string (high E to low E), and fret numbers indicate which fret to press. Rhythm and timing are represented horizontally.

Example output:

```
e|---------------------
B|------1------------
G|---2----------------
D|-3-----------------
A|--------------------
E|--------------------
```

The system processes video input of guitar performance and generates tab representing the notes played, with fret positions mapped to the six strings of a standard guitar.