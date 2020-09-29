
**vscode_PHP_Remote_Debugging**

**DEBUG MACHINE**
1. Download and Install Visual Studio code 
   https://code.visualstudio.com/

2. Install "PHP Extension Pack" from EXTENSIONS:MARKETPLACE menu
   ![](https://user-images.githubusercontent.com/8014497/94507249-f2c8e200-022c-11eb-849d-678e537aa71b.png)

**WEB SERVER**

3. Install XDebug I highly recommend you to run a command "php -r phpinfo();" into your terminal(cmd/bash), then copy the output and paste it into the [XDebug installation wizard](https://xdebug.org/wizard). It will analyze it and give you tailored installation instructions for your environment.

4. [Configure PHP to use XDebug](https://xdebug.org/docs/install#configure-php) by adding zend_extension=path/to/xdebug in php.ini file.

5. Enable remote debugging in your php.ini:<br>
   [XDebug]<br>
   xdebug.remote_enable = 1<br>
   xdebug.remote_autostart = 1<br>

6. Restart your web server to reload the settings.

7. Verify your installation by checking your phpinfo() output for an XDebug section

**DEBUG MACHINE**
1. VS Code Configuration
   In your project, go to the debugger and hit the little gear icon and choose PHP. A new launch configuration will be created for you with two configurations:

   *  Listen for XDebug This setting will simply start listening on the specified port (by default 9000) for XDebug. If you configured XDebug like recommended above, everytime you make a request with a browser to your webserver or launch a CLI script XDebug will connect and you can stop on breakpoints, exceptions etc.
   *  Launch currently open script This setting is an example of CLI debugging. It will launch the currently opened script as a CLI, show all stdout/stderr output in the debug console and end the debug session once the script exits.


    


   
    



