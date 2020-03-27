* [Bitfields](https://www.pagetable.com/?p=250)
```C
typedef union
  {
    Byte    byte_access[2];         /* provides byte-access */
    UInt16  word_access;            /* provides word-access */
    /* the flags... */
    struct
    { /* unnamed struct; sonst werden alle bits auf ein und dasselbe gemapped */
    Byte    field0      :1;     /* 0  */
    Byte    field1      :1;     /* 1  */
    Byte    field2      :1;     /* 2  */
    Byte    field3      :1;     /* 3  */
    Byte    field4      :1;     /* 4  */
    Byte    field5      :1;     /* 5  */
    Byte    field6      :1;     /* 6  */
    Byte    field7      :1;     /* 7  */
    Byte    field8      :1;     /* 8  */
    Byte    field9      :1;     /* 9  */
    Byte    field10     :1;     /* 10 */
    Byte    field11     :1;     /* 11 */
    Byte    reserved0   :5;
    };
  } flags;
```