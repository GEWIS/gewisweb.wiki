# Setting it up
We recommend following the documentation steps of your IDE to set up a debugging environment. The Git repository contains sensible defaults for [debugging with PhpStorm](https://www.jetbrains.com/help/phpstorm/debugging-with-phpstorm-ultimate-guide.html#debugging-a-php-web-application).

If you use PhpStorm, all you need to do to start debugging is to enable the 'Start listening for debug connections' feature on the right top of your IDE. If a PHP error occurs inside the container, you will be able to inspect this within the IDE. An easy way to trigger this is by running the PHPUnit tests from within the IDE using the 'Debug'-button. You can also add breakpoints in the code as with most other IDEs.

# Troubleshooting
## Firewall
Your firewall may block debug connections coming from the Docker container. If you use UFW, you can allow all connections from Docker containers using `sudo ufw allow from 172.16.0.0/12`.