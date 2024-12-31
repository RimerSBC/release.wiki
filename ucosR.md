# ucosR - Microcontroller operating system for Rimer SBC

ucosR is a minimalistic operating system based on [FreeRTOS](https://www.freertos.org/) kernel with a complete board support package and controlled by a console shell (rshell).

The system is compiled separately to allow for the addition of a custom FW without the necessity of compiling all Rimer FW interfaces.
## Interfaces
Rshell controls devices through "software modules or groups" known as ***interfaces***. These interfaces allow for organized management and interaction with various hardware functions. Users can get a list of all available interfaces by command "iface":

        sys>iface
         sys : System hardware control
         utl : Command line utility
         sd : SD card FAT control
         ...

Each interface is given a unique name, which can be selected by typing "name" followed by the colon in the command line.

        sys>sd:
        sd>

Each interface includes a dedicated help command that provides guidance on its functions. This can be invoked simply by typing '?' and pressing Enter. 

        sys>help
        [ sys ]
          reboot - System reboot
          off - System power off

To receive system-wide help information, you can append any parameter to the help command:

        sys>help a
        [ \ ]
          help - Show this help
          ? - Shortcut for help
        ...

Summary:
This modular approach enhances the flexibility and usability of device control within software systems, allowing users to efficiently manage hardware functions through clearly defined interfaces.