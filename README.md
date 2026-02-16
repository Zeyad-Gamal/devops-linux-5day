#Linux Day 5 Assignment

1. Create a directory structure in your home folder named webapp-deploy :

 I used `mkdir config bin backup`


2. Inside ~/webapp-deploy/config/, create a file named app_settings.conf :

 I used `sudo nano ~/webapp-deploy/config/app_settings.conf`


3. Add the following content to it:
	DATABASE_HOST=localhost
	DATABASE_PORT=3306

 I used `sudo nano also to add these to it`


4. Create a hard link named production_settings.conf inside the ~/webapp-deploy/backup/ directory that points to the original app_settings.conf.

 I used `ln ~/webapp-deploy/config/app_settings.conf ~/webapp-deploy/backup/production_settings.conf` to make the hard link


5. Checking the inode numbers of both files. Save the output of the inode verification command to a file named hardlink_proof.txt.

 I used ` ls -li ~/webapp-deploy/config/app_settings.conf ~/webapp-deploy/backup/production_settings.conf > ~/devops-linux-5day-repo/hardlink_proof.txt`


6. Create a symbolic link named current_config inside ~/webapp-deploy/bin/ that points to the original ~/webapp-deploy/config/app_settings.conf file.

 I used `ln -s ~/webapp-deploy/config/app_setting.conf ~/webapp-deploy/bin/current_config`


7. Verify the symlink works by displaying the contents of current_config using cat. Append this verification output to a file named symlink_proof.txt.

 I used `cat current_config` to display the contents to verif the symlink works .. and it work correctly
 
 I used `cat current_config >> ~/devops-linux-5day-repo/symlink_proof.txt` to append the current_config file to symlink_proof.txt


8. Create a tar archive (uncompressed) named config_backup.tar containing only the contents of the ~/webapp-deploy/config/ directory.

 I used `tar -cvf ~/webapp/config_backup.tar ~/webapp-deploy/config/`


9. Store this archive in the ~/webapp-deploy/backup/ directory.
 I used `mv config_backup.tar ~/webapp-deploy/backup/`.


10. Verify the archive contains the expected files by listing its contents without extracting. Save this listing to a file named archive_contents.txt

 I used `tar -tvf ~/webapp-deploy/backup/config_backup.tar` to listing the content

 and `tar -tvf ~/webapp-deploy/backup/config_backup.tar > archive_contents.text` to Save this listing to a file named archive_contents.txt


11. Create a gzip-compressed tar archive webapp_deploy.tar.gz containing all contents of the entire ~/webapp-deploy/ directory (including config, bin, backup, and all files).
&
12. Store this compressed archive in your home directory (~).

In one step:

 I used `tar -czvf ~/webapp_deploy.tar.gz -C ~ webapp-deploy` to create the gzip-compressed tar archive and then store it on home directory


13. -  Use a single command to display the sizes of both:
	o ~/webapp-deploy/backup/config_backup.tar 
	o ~/webapp-deploy/webapp_deploy.tar.gz (after moving it)

   I used `sudo ls -lh ~/webapp-deploy/backup/config_backup.tar ~/webapp-deploy/webapp_deploy.tar.gz`

    -  Save this size comparison output to a file named size_comparison.txt:

   I used `sudo ls -lh ~/webapp-deploy/backup/config_backup.tar ~/webapp_deploy.tar.gz > ~/devops_liunx-day5-repo/size_comparison.txt`




### All requires Done .....
