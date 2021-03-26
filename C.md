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

* [Arduino String List in PROGMEM](https://forum.arduino.cc/index.php?topic=457270.msg3142468#msg3142468)
```C
// Strings
const char string1[] PROGMEM =  "Text String 1";
const char string2[] PROGMEM =  "Text String 2 abc";

// Liste mit diesen Strings
const char* const stringListA[] PROGMEM = {string1, string2};

// Pointer auf diese Liste
const char* const * pStringList;
pStringList = stringListA;

// Strings aus dem Progmem lesen und in Buffer kopieren
char buffer[64];
strcpy_P(buffer, (char*)pgm_read_word(&(stringList[i])));
```

* [constant pointer vs pointer on a constant value](https://stackoverflow.com/a/23755549)

  To parse complicated types, you start at the variable, go left, and spiral outwards. If there aren't any arrays or functions to worry about (because these sit to the right of the variable name) this becomes a case of reading from right-to-left.

  So with `char *const a;` you have `a`, which is a `const` pointer (`*`) to a `char`. In other words you can change the char which `a` is pointing at, but you can't make `a` point at anything different.

  Conversely with `const char* b`; you have `b`, which is a pointer (`*`) to a `char` which is `const`. You can make `b` point at any char you like, but you cannot change the value of that char using `*b = ...;`.

  You can also of course have both flavours of const-ness at one time: `const char *const c;`.

* [C gibberish ↔ English](https://cdecl.org/)
