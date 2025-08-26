📦 MTK Fastboot & ADB Tool (with FRP + Bulk Flash)
A command-line utility for MediaTek-based Android devices that simplifies common Fastboot and ADB operations — including flashing partitions, unlocking bootloaders, erasing FRP, and installing APKs. Designed for power users and ROM developers working with devices like the Infinix X6731.

⚙️ Features
• 	🔧 Fastboot operations: flash, boot, erase, format, reboot, unlock
• 	📱 ADB operations: install APKs, push/pull files, shell access, reboot modes
• 	🔓 FRP bypass via Fastboot
• 	🚀 One-click bulk flashing of multiple partitions
• 	✅ Auto-detects from environment, local folder, or system PATH

🖥️ Requirements
• 	Python 3.6+ https://www.python.org/
• 	 and  binaries (from Android SDK Platform Tools)
• 	Windows or Linux (tested on both)

📁 Setup
1. 	Place and n the same folder as this script, or ensure they’re in your system PATH.
2. 	Ensure all les for flashing are in the same directory or provide full paths when prompted.
3. 	Run the script:
  Or
         just download  https://t.me/ghokielrom/5694

     
📋 Menu Overview


🚀 Flash Full Image Set (Option 17)
This option flashes all critical partitions simultaneously. The following files must be present: 

  Put all .img in dist folder.

If any file is missing, it will be skipped and reported as such. Flashing stops if any partition fails.

⚠️ Warnings
• 	Unlocking the bootloader will wipe all data.
• 	Erasing FRP will remove Google account protection.
• 	Always verify your files before flashing to avoid bricking your device.

🧠 Tips
• 	You can customize the bulk flash list by editing the variable in the script.
• 	Add dry-run or logging features if you want more control or traceability.
• 	For Infinix X6731, make sure you’ve unlocked the bootloader before flashing.