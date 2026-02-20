Welcome to the 386API wiki!

This is documentantion for [386 API](https://www.nexusmods.com/mywintercar/mods/1805)

# 386API
* [[Creating Command|Example-Use#how-to-create-command]]
* [[Creating Diskette|Example-Use#how-to-create-diskette]]
* [[Example code|Example-Use#code-example]]

### How to create command

### How to create diskette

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