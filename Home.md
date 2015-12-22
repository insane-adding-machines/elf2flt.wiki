Welcome to the elf2flt wiki!


I built elf2flt for frosted using:
```
./configure --target=arm-none-eabi \
--prefix=/usr/local \
--with-libbfd=$(PWD)/binutils-2.25.1/bfd/libbfd.a \
--with-libiberty=$(PWD)/binutils-2.25.1/libiberty/libiberty.a \
--with-bfd-include-dir=$(PWD)/binutils-2.25.1/bfd \
--with-binutils-include-dir=$(PWD)/binutils-2.25.1/include LDFLAGS=-ldl
```