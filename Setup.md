1. Place the content of the `tsfw_src` folder (or the folder itself) somewhere in your filesystem. Best place is outside the document root of your webserver.
2. Go to your project folder inside the document root of the webserver where you want to use the framework. Copy the `site` folder and `.htaccess` file delivered with the framework into it and also create a file called `index.php` with content 

        ```php
        <?php 

        require_once '/path/to/your/fw_source/framework.php'; 

        /* EOF */
        ```
3. Congratulations you just set up the framework with its standard site.