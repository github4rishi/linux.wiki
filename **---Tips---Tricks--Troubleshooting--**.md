  
 **
   Tips 
   Tricks
   Troubleshooting 
   
 **

1. command to start network service in rocky8
	- systemctl restart NetworkManager.service
	
2. To get all services in firewall:
	- firewalld-cmd --get-services 
		
3. choose binary to use
   - alternatives --config python
   
4. set time in rocky8
   - timedatectl list-timezones
   - timedatectl
   - yum install chrony -y
   - config file:
		/etc/chrony.conf
	- chronyd -q '<NTP server to sync> iburst'		
    - systemctl start chronyd
	- systemctl enable chronyd
	- verify:
		chronyc tracking
	- check sources
		chronyc sources
		
5. To create large files:
		- fallocate -l <file_size> <file_name>
		- fallocate -l 5K test2.txt 
		

6. PEM and PPK keys: 
	- Scope : only windows 
	- PuTTY does not support the PEM (Privacy Enhanced Mail) key format
	- The key downloaded from AWS is PEM format, so it must be converted to PPK (PuTTY Private Key)
    - PuTTYgen(Putty Key Generator) converts PEM key files to PPK format
     
	- Steps: To convert the .pem file to .ppk follow below points:
 
	1. First you need to download Putty from here.
	2. Then run puttygen to convert .PEM file to .PPK file.
	3. Start puttygen and select “Load”
	4. Select your .PEM file.
	5. Putty will convert the .PEM format to .PPK format.
	6. Select “Save Private Key” A passphrase is not required but can be used if additional security is required.
	
	side note: sometime we may need to change the some parameters while saving the private key, 
			   that is PPK file version from 3 to 2 or 2 to 3, it depends.
			   
			
			
     



