### 6.1.5 Installation Method

SPOTPAK is developed as a plug-in type application.
The content displayed on the TP is written in HTML and JavaScript, and it communicates with a Python program that transfers the user's operation requests to the main program.

The provided software contains all the functions described in this manual, but it may be modified to meet user-specific requirements.
Please follow the procedure below to install the plug-in program.


<br>



 [Installation Procedure]

 - 1. Save the "spotpak" plug-in program to a USB drive.

 - 2. Connect the USB drive to the TP.

 - 3. Navigate to: Service > 5: File Management > USB > 'spotpak' folder > Copy

 - 4. Go to: MAIN > apps > Paste

 - 5. Reboot the controller.

 - 6. Navigate to: System > Application Parameters > Spot Welding > Welder Interface (SPOTPAK)

When updating an existing installation, replace only the program files specified in the release instructions. Keep the site's characteristic files (`.NS` series), backups (`.ND` series), error signal settings (`fault_inputs.json`), and error history (`fault_history.json`) in `spotpak/WelderIF`. Do not delete the existing app folder or overwrite site data with files from another controller.

 <br>

 {% hint style="info" %}  
Currently, the "spotpak" folder is provided individually upon request by the spot function development team. However, once a plugin installation/distribution program is deployed on the website, users will be able to download it directly.

When the development of this function is completed, a link to the relevant page will be provided.  
{% endhint %}