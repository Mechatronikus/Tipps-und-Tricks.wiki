* [Regular expression to match a line that doesn't contain a word](https://stackoverflow.com/a/406408)

  `^((?!word).)*$`

* [How to redirect output to a file from within cron?](https://unix.stackexchange.com/a/52332)

  `*/1 * * * * /home/user/script.sh >> /home/user/script.log 2>&1`

* [Arduino Bootloader flashen](https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader/all#uploading-code---hard-way)
  1. Fusebits: `Extended: 0x05`   `High: 0xD6`   `Low: 0xFF`
  2. Firmware flashen
  3. Lockbits setzen: `0x0F`