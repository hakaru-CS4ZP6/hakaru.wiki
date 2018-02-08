_**This is absolutely necessary if you would rather not be restricted to command-line editors when writing tests. This will also allow you to test on the latest hakaru code on the server, while committing changes only to your personal branch on our fork.**_

### STEP 1
[Set up your ssh keys so you can ssh into the maple server without entering your password](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

### STEP 2
On the maple server, clone the hakaru from the main fork of hakaru. Keep note of the path, we will use it later on in **STEP 5**

### STEP 3
[Install SFTP in Sublime](https://wbond.net/sublime_packages/sftp/installation)

### STEP 4
In Sublime, open the folder where you have cloned this repo locally (You can do this from `File > Open Folder...`). Right-click hakaru's root folder pick `SFTP/FTP > Map to Remote...`. This generates an `sftp-config.json` file in the project root.

![](https://imgur.com/Do3VsoO.png)

### STEP 5
In `sftp-config.json` make the following changes:
* Make sure you have `"type": "sftp"`
* Change `"upload_on_save"` to `true`. This makes it so that code changes on your local machine are automatically uploaded to the remote machine when you hit Save.
* Change `"host"` to the maple server address
* Change `"user"` to your MacID
* Change `"remote_path"` to the path of the folder you created in **STEP 2**
* In the `"ignore_regexes"` array add `"\\.git.*"`. This is a precaution to prevent you from running git commands on the remote server. This is to avoid complications that may arise from having a cycle between GitHub, your local machine and the maple server.

### STEP 6
In Sublime again, right-click the `hakaru` folder and click `SFTP/FTP > Sync Local -> Remote...`. Click `Yes`

![](https://imgur.com/xSe17xJ.png)

Check the `hakaru` folder you made on the maple server earlier and check that everything from your locally cloned hakaru folder has been copied over.

### STEP 7
On the remote server now, install hakaru (`stack install`) and you should be good to go!

# NOTES TO KEEP IN MIND GOING FORWARD
* Don't add sftp-config.json to your commits! If you find yourself having to re-clone the repo a lot it might be a good idea to create a backup.
* Run git commands locally
* When switching branches, it is a good idea to re-do **STEP 6** (`SFTP/FTP > Sync Local -> Remote...`). 