Welcome to the 386API wiki!

This is documentantion for [386 API](https://www.nexusmods.com/mywintercar/mods/1805)

# 386API
* [Command](#command)
* [Diskette](#diskette)
    * [Diskette Texture](#diskette-texture)
* [I386 PC](#i386-pc)
    * [Modem Connection](#modem-connection)
    * [Modem Cord](#modem-cord)
    * [Phone Bill](#phone-bill)
    * [Command Arguments](#command-arguments)
    * [Baud Rate](#baud-rate)
    * [New line](#new-line)
    * [Write](#write)
    * [Write New Line](#write-new-line)
    * [Clear Screen](#clear-screen)
    * [Get Key](#get-key)
    * [Get Key Down](#get-key-down)
    * [Get Key Up](#get-key-up)

* [Example code](#code-example)

### Command
```cs
public static Command Create(string exe, Func<bool> enter, Func<bool> update)
```
Creates a new command
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **exe**                | The exe name                                          |
| **enter**              | The on enter function                                 |
| **update**             | The on update function                                |

### Diskette
```cs
public static Diskette Create(string exe, Vector3 defaultPosition = default, Vector3 defaultEulerAngles = default)
```
Creates a new diskette
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **exe**                | The exe name                                          |
| **defaultPosition**    | The default spawn position (if there is no save data) |
| **defaultEulerAngles** | The default spawn rotation (if there is no save data) |

### Diskette texture
```cs
public void SetTexture(Texture2D texture)
```
Sets the diskette texture (128x128)
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **texture**            | The texture                                           |

See template texture: [Diskette Template Texture](https://github.com/tommojphillips/386API/blob/master/Resources/FLOPPY_BLANK.png)

### I386 PC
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

### Write New Line
```cs
public static void POS_WriteNewLine(string text)
```
Write a message to the console followed by a new line

### Write
```cs
public static void POS_Write(string text)
```
Write a message to the console

### Clear Screen
```cs
public static void POS_ClearScreen()
```
Clear the console screen

### Get Key Pressed
```cs
public static bool GetKey(KeyCode key)
```
Check if key is pressed

### Get Key Down
```cs
public static bool GetKeyDown(KeyCode key)
```
Check if key is down

### Get Key Up
```cs
public static bool GetKeyUp(KeyCode key)
```
Check if key is up

### Get Download Time
```cs
public static float GetDownloadTime(int bytes)
```
Get amount of time it would take to download x bytes with current baud rate

### Get Bps
```cs
public static float GetBps()
```
Get Baud rate in bytes per/second

### Start coroutine
```cs
public static Coroutine StartCoroutine(IEnumerator enumerator)
```

### Stop coroutine
```cs
public static void StopCoroutine(Coroutine coroutine)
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