Welcome to the 386API wiki!

This is documentantion for [386 API](https://www.nexusmods.com/mywintercar/mods/1805)

# 386API
* [Command](#command)
* [Diskette](#diskette)
    * [Diskette Texture](#diskette-texture)
* [386](#386)
    * [Check Modem Connection](#check-modem-connection)
    * [Check Modem Cord](#check-modem-cord)
    * [Check Phone Bill](#check-phone-bill)
    * [Check Args](#check-args)
* [Example code](#code-example)

### Command
```cs
public static Command Create(string exe, Func<bool> enter, Func<bool> update)
```
This function creates a new command
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **exe**                | The exe name                                          |
| **enter**              | The on enter function                                 |
| **update**             | The on update function                                |

### Diskette
```cs
public static Diskette Create(string exe, Vector3 defaultPosition = default, Vector3 defaultEulerAngles = default)
```
This function creates a new diskette
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **exe**                | The exe name                                          |
| **defaultPosition**    | The default spawn position (if there is no save data) |
| **defaultEulerAngles** | The default spawn rotation (if there is no save data) |

### Diskette texture
```cs
public void SetTexture(Texture2D texture)
```
This function sets the diskette texture (128x128)
| Variable               | Definition                                            |
| ---------------------- | ----------------------------------------------------- |
| **texture**            | The texture                                           |

See template texture: [Diskette Template Texture](https://github.com/tommojphillips/386API/blob/master/Resources/FLOPPY_BLANK.png)

### 386
```cs
public class I386
```
Accessing below properties are through static instance of I386 class

### Check Modem Connection
```cs
public static bool ModemConnected { get; }
```
This property allows the modder to check the modem connection. (modem cord connected and phone bill paid)

### Check Modem Cord
```cs
public static bool ModemCord  { get; }
```
This property allows the modder to check the modem cord is connected to the landline outlet.

### Check Phone Bill
```cs
public static bool PhoneBillPaid { get; }
```
This property allows the modder to check if the phone bill is paid. (not cut off)

### Check Args
```cs
public static string Args { get; }
```
This property allows the modder to access the arguments passed to the program when its started.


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

   // return true to exit command
   // return false to continue command
   return false; // continue
}

bool command_update() {
   // command update code; Called every update when command is used.

   if (I386.GetKey(KeyCode.LeftControl) && I386.GetKeyDown(KeyCode.C)) {
       return true; // exit
   }

   // return true to exit command
   // return false to continue command
   return false; // continue
}
```