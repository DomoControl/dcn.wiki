# Dynamic DNS Configuration 
* Create account in `www.noip.com`
* Go to `Hosts / Redirects` and create your hostname
* Login into your Raspberry PI
* Install **inadyn** with command: `sudo apt-get install inadyn`
* Create or modify configuration file with `sudo nano /etc/inadyn`

`--username your_username`  
`--password your_password`  
`--update_period 360`  
`--forced_update_period 14400`   
`--alias your_domain.ddns.net` 
`--dyndns_system default@no-ip.com` 
`--background`  
`--log_file /var/log/inadyn.log`  

* Rename file `inadyn` in `inadyn.conf`

* To start `inadyn` at bootup, `crontab -e` and add:  
`@reboot sudo /usr/sbin/inadyn`
