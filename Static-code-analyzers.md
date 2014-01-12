# Static Code Analysis

## scan-build

```bash
cd ext
mkdir report
phpize
scan-build -o report ./configure
scan-build -o report make
```

## cppcheck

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
