### 6.1.5 Official Release and Getting Started

SPOTPAK is included in the controller software starting with the official ${cont_model} V70.06 release. **You do not need to copy the plug-in from a USB drive or install it separately.**

On the TP, open **System → Application Parameters → Spot Welding → Welder Interface (SPOTPAK)**. For first-time communication and welder setup, see [6.1.4 Operating Procedure](4-procedure.md).

When updating an existing controller, follow the release instructions. Preserve the site data in `spotpak/WelderIF`: spec files (`.NS` series), backups (`.ND` series), error signal addresses (`fault_inputs.json`), and error history (`fault_history.json`). Do not delete these files or overwrite them with files from another site.
