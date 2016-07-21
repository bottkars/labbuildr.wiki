hostkeys are used for passwordless ssh auth with linux scenarios where available.
to use a hostkey, i recommend putty and pageant program to load a private key for an ssh session.


to use passwordless authentication with eg. putty and labbuildr, we first need to download putty from the [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) Site
 
the first task is to generate a key using PuttyGen
 
![image](https://cloud.githubusercontent.com/assets/8255007/17013529/7a02a046-4f1f-11e6-9a5c-3eb626cc36eb.png)
we then copy the key ( without ssh-RSA and the comment ) into the clipboard, and then save the file in a location for your private key.  
This is what the key might look like:  
`ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAIEAg7OXLsHkxRL+UQNk0tk/DubRM8cKph753jzNEOu8OQUgmkAp38tTN2Ao3vpj2DTwkI8OQ3nzsIyKfK6ceYHLdOB3Bkmvea8MapHujJPRNSydvmOyHMWGMXeAm5jG1og0v1OLRnB/eeLrJi3rG9WrLCLYvWzAdpH95F+QcomDI10=`  
next, we open the labbuildr powershell. 
within labbuildr powershell, there is a command called Set-LABHostKey  
simply run  

```Powershell
Set-LABHostKey -HostKey "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAIEAg7OXLsHkxRL+UQNk0tk/DubRM8cKph753jzNEOu8OQUgmkAp38tTN2Ao3vpj2DTwkI8OQ3nzsIyKfK6ceYHLdOB3Bkmvea8MapHujJPRNSydvmOyHMWGMXeAm5jG1og0v1OLRnB/eeLrJi3rG9WrLCLYvWzAdpH95F+QcomDI10="
```  
This will add the hostkey to the defaults.xml file
most deployments with linux files will now add the private key to the root/solution user authorized_keys
This is the example code for a standard vm deployment executed in my scripts:
```Powershell
        if ($Hostkey)  
            {  
            $Scriptblock = "echo 'ssh-rsa $Hostkey' >> /root/.ssh/authorized_keys"  
            Write-Verbose $Scriptblock  
            $NodeClone | Invoke-VMXBash -Scriptblock $Scriptblock -Guestuser $Rootuser -Guestpassword $Guestpassword  
            }  
```
This is handled automatically if a key is set.
 
To configure putty to automatically load the key on startup of windows, go to the start menu and rightclick to start --> run -->  and type in "shell:startup"
![image](https://cloud.githubusercontent.com/assets/8255007/17013603/ef126ed4-4f1f-11e6-984a-6645912e529e.png)  
this will open the autostart folder
create a shortcut for putty pageant.exe:

![image](https://cloud.githubusercontent.com/assets/8255007/17013620/0a34b5dc-4f20-11e6-8f55-3e91fea7c75f.png) 
once the shortcut has been created, we edit the shortcut to automatically load our created ppk fle on Windows Start:
Right click on the link and open Properties.
in the target field, add the Link to your ppk files(s)

`"C:\Program Files (x86)\PuTTY\pageant.exe" C:\Users\Karsten\Documents\Keys\private.ppk file2.ppk file3.ppk  `
 
doubleclick the link to load pageant right now to load your keys. 
Now we create a (new)  Putty Session. this can be done by right clicking "new Session" on the pageant icon in the tray

![image](https://cloud.githubusercontent.com/assets/8255007/17013651/35b6b32c-4f20-11e6-89fc-d4c900c5568b.png)
 
enter the details for the host to connect to 
![image](https://cloud.githubusercontent.com/assets/8255007/17013680/5b8a0b4e-4f20-11e6-9ed2-212311fa2a81.png)
in connection-->data specify the username for autologon ( here: root)

 
do not forget to save the session at the end !
You now can start a putty session by right clicking pageant-->saved session from the tray icon:
 
![image](https://cloud.githubusercontent.com/assets/8255007/17013706/7966e95c-4f20-11e6-8ee3-854c8e779b14.png)
