Welcome to the 386API wiki!

This is documentation for [386 API](https://www.nexusmods.com/mywintercar/mods/1805)

# 386API
* [Command](#command)
    * [Add External command](#external-command)
    * [Add Built-in command](#built-in-command)
    * [Arguments](#command-arguments)
* [Diskette](#diskette)
    * [Create Diskette ](##diskette-create)
    * [Diskette texture](#diskette-texture)
* [Bulletin board system (BBS)](#bulletin-board-system)
    * [BBS Add command](#add-command)
* [I386 PC](#i386-pc)
    * [Modem connection](#modem-connection)
    * [Modem cord](#modem-cord)
    * [Phone bill](#phone-bill)
    * [Command arguments](#command-arguments)
    * [Baud rate](#baud-rate)   
    * [Write to console](#write)
        * [New line](#new-line)
        * [Write](#write)
        * [Write New Line](#write-new-line)
        * [Clear Screen](#clear-screen)
    * [Get Char](#get-char)
        * [Clear Char Buffer](#clear-char-buffer)
    * [Get KeyCode](#get-keycode)
        * [Clear KeyCode Buffer](#clear-keycode-buffer)
    * [Get Key](#get-key)
    * [Get Key Down](#get-key-down)
    * [Get Key Up](#get-key-up)

* [Example code](#code-example)

# Command
```cs
public class Command
```
Accessing below functions are through static instance of Command class

### External Command
```cs
public static Command Create(string exe, Func<bool> enter, Func<bool> update)
```
Creates a new command. External commands need to be installed into the PC (or run straight from the diskette). Either via a diskette or the BBS system.
| Variable               | Definition                                            | Required |
| ---------------------- | ----------------------------------------------------- | -------- |
| **exe**                | The exe name                                          | Yes      |
| **enter**              | The on enter function                                 | No       |
| **update**             | The on update function                                | No       |

Usage:
```cs
Command.Create("example", command_enter, command_update);
```

### Built-in Command
```cs
public static Command CreateBuiltIn(string exe, Func<bool> enter, Func<bool> update)
```
Creates a new built in command. Built-in commands are already on the PC. (like `dir`)
NOTE: built-in commands currently do not show up in the directory listings.
| Variable               | Definition                                            | Required |
| ---------------------- | ----------------------------------------------------- | -------- |
| **exe**                | The exe name                                          | Yes      |
| **enter**              | The on enter function                                 | No       |
| **update**             | The on update function                                | No       |

Usage:
```cs
Command.CreateBuiltIn("example", command_enter, command_update);
```

# Diskette
```cs
public class Diskette
```
Accessing below functions are through static instance of Diskette class

### Diskette create
```cs
public static Diskette Create(string exe, Vector3 defaultPosition = default, Vector3 defaultEulerAngles = default)
```
Creates a new diskette
| Variable               | Definition                                            | Required |
| ---------------------- | ----------------------------------------------------- | -------- |
| **exe**                | The exe name                                          | Yes      |
| **defaultPosition**    | The default spawn position (if there is no save data) | No       |
| **defaultEulerAngles** | The default spawn rotation (if there is no save data) | No       |

Usage:
```cs
Diskette.Create("example");
```

### Diskette texture
```cs
public void SetTexture(Texture2D texture)
```
Sets the diskette texture (128x128)
| Variable               | Definition                                            | Required |
| ---------------------- | ----------------------------------------------------- | -------- |
| **texture**            | The texture                                           | Yes      |

See template texture: [Diskette Template Texture](https://github.com/tommojphillips/386API/blob/master/Resources/FLOPPY_BLANK.png)

Usage:
```cs
diskette.SetTexture(texture);
```

# Bulletin Board System
```cs
public class BulletinBoardSystem
```
Accessing below functions are through static instance of BulletinBoardSystem class

### Add Command
```cs
public static void Add(string exe, int kb = 320)
```
Adds a command to the BBS system
| Variable               | Definition                                            | Required |
| ---------------------- | ----------------------------------------------------- | -------- |
| **exe**                | The exe name                                          | Yes      |
| **kb**                 | The exe size in kb                                    | No       |

Usage:
```cs
BulletinBoardSystem.Add("example", 5);
```

# I386 PC
```cs
public class I386
```
Accessing below properties are through static instance of I386 class

### Modem Connection
```cs
public static bool ModemConnected { get; }
```
Check the modem connection. (modem cord connected and phone bill paid)

### Modem Cord
```cs
public static bool ModemCord  { get; }
```
Check the modem cord is connected to the landline outlet.

### Phone Bill
```cs
public static bool PhoneBillPaid { get; }
```
Check if the phone bill is paid. (not cut off)

### Command Arguments
```cs
public static string[] Args { get; }
```
The arguments passed to the program when its started.

### Baud Rate
```cs
public static float Baud { get; set; }
```
The baud rate

### New line
```cs
public static void POS_NewLine()
```
New line to console

Usage:
```cs
I386.POS_NewLine();
```

### Write New Line
```cs
public static void POS_WriteNewLine(string text)
```
Write a message to the console followed by a new line

Usage:
```cs
I386.POS_WriteNewLine("testing123");
```

### Write
```cs
public static void POS_Write(string text)
```
Write a message to the console

Usage:
```cs
I386.POS_Write("testing123");
```

### Clear Screen
```cs
public static void POS_ClearScreen()
```
Clear the console screen

Usage:
```cs
I386.POS_ClearScreen();
```

### Get Char
```cs
public static char POS_GetChar()
```
Get char from console.
Returns the character that has been entered. 
if no character is entered, returns '\0'
if backspace is entered, returns '\b'
if enter (return) is entered, returns '\n'
if tab is entered, returns '\t'

Usage:
```cs
char c = I386.POS_GetChar();
```
### Clear char buffer
```cs
public static void POS_ClearCharBuffer()
```
Clears the char buffer

Usage:
```cs
I386.POS_ClearCharBuffer();
```

### Get KeyCode
```cs
public static KeyCode POS_GetKeyCode()
```
Get keycode from console
Returns the KeyCode that has been entered.
if no keycode is entered, returns KeyCode.None

Usage:
```cs
KeyCode code = I386.POS_GetKeyCode();
```

### Clear KeyCode buffer
```cs
public static void POS_ClearKeyBuffer()
```
Clears the keycode buffer

Usage:
```cs
I386.POS_ClearKeyBuffer();
```

### Get Key Pressed
```cs
public static bool GetKey(KeyCode key)
```
Check if key is pressed

Usage:
```cs
I386.GetKey();
```

### Get Key Down
```cs
public static bool GetKeyDown(KeyCode key)
```
Check if key is down

Usage:
```cs
I386.GetKeyDown();
```

### Get Key Up
```cs
public static bool GetKeyUp(KeyCode key)
```
Check if key is up

Usage:
```cs
I386.GetKeyUp();
```

### Get Download Time
```cs
public static float GetDownloadTime(int bytes)
```
Get amount of time it would take to download x bytes with current baud rate

Usage:
```cs
string text = "testing123";
int bytes = text.Length;
I386.GetDownloadTime(bytes);
```

### Get Bps
```cs
public static float GetBps()
```
Get Baud rate in bytes per/second

Usage:
```cs
I386.GetBps();
```

### Start coroutine
```cs
public static Coroutine StartCoroutine(IEnumerator enumerator)
```
Start a coroutine

Usage:
```cs
Coroutine coroutine = I386.StartCoroutine(enumerator);
```

### Stop coroutine
```cs
public static void StopCoroutine(Coroutine coroutine)
```
Stop a coroutine.

Usage:
```cs
I386.StopCoroutine(coroutine);
```

### Code example
```cs
void Load() {
    // If 386API is an optional mod, best way is to not use global namespace "using I386API;"

    // Create command. both enter and update functions are optional. Use "null" if not needed.
    I386API.Command command = I386API.Command.Create("example", command_enter, command_update);
    
   // Create diskette
   I386API.Diskette diskette = I386API.Diskette.Create("example", new Vector3(-10f, 0f, 0f), new Vector3(270f, 0f, 0f));

   // Load diskette texture (from internal resource)
   Texture2D texture = new Texture2D(128, 128);
   texture.LoadImage(Properties.Resources.FLOPPY_FINES);

   // Set diskette texture
   diskette.SetTexture(texture);
}

bool command_enter() {
   // command enter code
   I386API.I386.POS_WriteNewLine("example command");

   // return true to exit command
   // return false to continue command
   return false; // continue
}

bool command_update() {
   // command update code; Called every update when command is used.

   I386API.I386.POS_ClearScreen();
   I386API.I386.POS_WriteNewLine("Press CTRL+C to exit");

   if (I386API.I386.GetKey(KeyCode.LeftControl) && I386API.I386.GetKeyDown(KeyCode.C)) {
       return true; // exit
   }

   // return true to exit command
   // return false to continue command
   return false; // continue
}
```