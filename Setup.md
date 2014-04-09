The setup of the framework is very straight forward.

1. Place the content of the `tsfw_src` folder (or the folder itself) somewhere in your filesystem. Best place is outside the document root of your webserver.
2. Go to your project folder inside the document root of the webserver where you want to use the framework.
3. Copy the `site` folder into it
4. Copy the `.htaccess` file into the project folder (if you're on Apache) or include the `.nginx` file in your server configuration (if you're on nginx) 
5. Create a file called `index.php` with following content 

    ```php
    <?php 
    
    require_once '/path/to/your/fw_source/framework.php'; 
    
    /* EOF */
    ```

3. Congratulations! You just set up the framework with its standard site.