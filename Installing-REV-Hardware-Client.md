> [!NOTE]
> REV Hardware Client is *Windows only*. However, Linux support through [Wine](https://www.winehq.org/) appears to be stable through testing

# Installing REV Hardware Client on Windows

**Requirements**
- Windows 10 or later

Download the installer from [here](https://docs.revrobotics.com/rev-hardware-client). The bundled version is not necessary in this case as we install that software separately.

Next, run the downloaded installer, and click through the prompts.

![REV Hardware Client Installer](https://github.com/user-attachments/assets/06af53b0-996a-4c98-9a5a-282a5a70051b)

Once the installer is finished installing, you're done!

# Installing REV Hardware Client on Linux

> [!Caution]
> Although there is not much risk when using REV Hardware Client alone with Wine on Linux. Be wary when updating firmware on any devices. REV Hardware Client wasn't designed for Linux. As such, there is no guarantee that firmware updates will succeed. Use at your own risk.

> [!NOTE]
> Before installing, make sure that your Wine prefix is set to Windows 10 or higher, not doing so will leave you with an error saying that this can only run on Windows 10 or later. If you are unsure on how to set that, I would recommend installing [Winetricks](https://gitlab.winehq.org/wine/wine/-/wikis/Winetricks) to help aid with the configuration of Wine

**Requirements**
- Linux
- Wine v9 or later

Download the installer from [here](https://docs.revrobotics.com/rev-hardware-client). The bundled version is not necessary in this case as we install that software separately.

Next, if you have Wine installed that gives you the "Run with Wine Windows Program Loader" prompt, just run the installer directly

If not, make sure Wine is installed first, you can check that it is installed by opening your preferred terminal window and running `wine --version`. You should get an output like `wine-9.20`. If not, Wine is not installed and you will have to go through the installation process.  
If Wine is installed but you can't run the installer directly, you'll have to run it through the terminal first. Open your preferred terminal and run the command `wine "path-to-installer.exe"`. This should launch the installer and you can continue with the next step.

After running the installer, the installation will continue just like within Windows. Follow the prompts, wait for the installation to complete and you're done!

