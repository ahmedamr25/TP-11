# TP-11
<img width="1467" height="522" alt="1" src="https://github.com/user-attachments/assets/a27cdc6f-cf79-445f-bacc-d326bc3aaa43" />


<img width="1011" height="183" alt="2" src="https://github.com/user-attachments/assets/83f5e0ac-0705-4c0b-9adc-754feef9ca2b" />

<img width="1215" height="663" alt="3" src="https://github.com/user-attachments/assets/db418601-2db0-4a40-922c-84f350b6f061" />


 Contexte
Tu as tenté de contourner la détection de root d’une application Android (com.pwnsec.firestorm) sur un émulateur (Android Emulator 5554), en utilisant Frida et un script JavaScript (bypass_root.js).

 Ce qui a bien fonctionné
Frida‑server correctement déployé

adb root → OK

adb push frida-server → OK

chmod 755 → OK

Lancement sur 0.0.0.0 → OK

Application spawnée avec succès

frida -U -f com.pwnsec.firestorm -l bypass_root.js → OK

Certains hooks JavaScript se sont activés

[+] Hook Build.TAGS -> release-keys

[+] Hooks Runtime.exec installés

[+] Java layer bypass installed
