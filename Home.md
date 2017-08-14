# Welcome to the ToggleLight wiki!
## Set up as a linux service:
1. Copy "toggle_light" to "/etc/init.d/toggle_light"
2. Assign read&write policies to the file: "sudo chmod 755 /etc/init.d/toggle_light"
3. Start the script: "sudo /etc/init.d/toggle_light start"
4. Stop the script: "sudo /etc/init.d/toggle_light stop"
5. Start the script on boot up: "sudo update-rc.d toggle_light defaults"
6. Remove the script from boot up: "sudo update-rc.d toggle_light remove"