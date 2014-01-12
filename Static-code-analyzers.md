## scan-build
scan-build is a command line utility that enables a user to run the static analyzer over their codebase as part of performing a regular build (from the command line).

```bash
cd ext
mkdir report
phpize
scan-build -o report ./configure
scan-build -o report make
```

## cppcheck
During a project build, as source files are compiled they are also analyzed in tandem by the static analyzer.

```bash
cd ext
phpize
./configure
php-config --includes | sed -r 's/^-I//; s/ -I/\n/g' > includes.txt
cppcheck --includes-file=includes.txt --enable=all .
```

## sparse

```bash
cd ext
phpize
./configure CC=cgcc CFLAGS="-Wsparse-all"
```
