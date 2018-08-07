# Unable to create directory wp-content/uploads/2018/08. Is its parent directory writable by the server?

## While uploading a new wordpress theme if the error occurs:  
   * you need to add the following command in the _wp-config.php_ file 
***
> define( 'FS_METHOD', 'direct' ); 
   * Now we need to give the full permission to _htdocs _folder
***
> sudo chmod 777 -R /opt/lampp/htdocs

Hopefully this will work.