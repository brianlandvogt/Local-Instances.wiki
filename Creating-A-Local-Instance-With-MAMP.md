1.) Create a new folder on the desktop and name it **local_instances**.

2.) Download **Wordpress**, move it into the folder **local_instances**, and rename it to **sc_org**.

3.) In **sc_org**, re-name the folder **wp-content** to **_master**.

4.) In the terminal navigate to the folder **sc_org** using `cd desktop`, then `cd local_instances`, then `cd sc_org`.

5.) Run the command `git clone https://github.com/StoryCorps/storycorps.org.git wp-content` to create a new folder in **sc_org**.

6.) Open **MAMP** and select **Preferences**. Under **Ports** make sure **Apache Port** equals `80` and **MySQL Port** equals `3306`.

7.) Under **Web Server** select the folder icon next to **Document Root**. In the new window, select **Desktop**, **local_instances**, **sc_org**, and then click **Select**.

8.) In **MAMP** select **Start Servers** and then select **Open WebStart page** which will open a new tab in your browser.

9.) In the new tab, select **Tools**, and then **phpMyAdmin**.

10.) Select **New** and create a new database called **sc_org**. 

11.) In the **sc_org** folder, open the folder **wp-config-sample.php** using **Atom**.

12.) Make the following alterations in **Atom**:

|   Line  |                Original                 |           Change To           |
| :-----: | :-------------------------------------: |:-----------------------------:| 
|    23   | define('DB_NAME', 'database_name_here') |  define('DB_NAME', 'sc_org')  | 
|    26   |    define('DB_USER', 'username_here')   |   define('DB_USER', 'root')   |
|    29   | define('DB_PASSWORD', 'password_here')  | define('DB_PASSWORD', 'root') | 

13.) In the terminal, use the command `ifconfig` and find your IP Address under the heading *eth0* and next to *inet*. 

14.) In Atom, directly under `<?php` enter the following with *your_ip_address* replaced with your actual IP Address:   
`define('WP_SITEURL', 'http://your_ip_address');`  
`define('WP_HOME', 'http://your_ip_address');`

15.) Save the file in **Atom** and re-name it **wp-config.php**.  

16.) Download the file **scorg.sql** onto the desktop and in the terminal execute the command:   
`/Applications/MAMP/Library/bin/mysql -u root -proot sc_org < ~/Desktop/scorg.sql`

17.) If `ERROR 2006` occurs, enter `/Applications/MAMP/Library/bin/mysql -u root -proot` into the terminal and then ` set global max_allowed_packet=64*1024*1024;`

18.) Check **phpMyAdmin** to make sure that the file **sc_org** is now populated.

19.) In the browser enter your IP Address with `/wp-admin` attached at the end.

20.) If issues persist, try changing the permalink by navigating to **wp-content** in the terminal and entering `mv themes _themes`. Re-do step 19 and if successful, enter `mv _themes themes` into the terminal. 
