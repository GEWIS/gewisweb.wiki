To aid the development process, several development aids are included in the [Makefile](https://github.com/GEWIS/gewisweb/blob/master/Makefile).

You can now use the following commands from the `Makefile` as well:
* `make phpcbf` before committing to beautify your changes according to the PSR1 and PSR12 standards.
* `make phpcsfix` to beatify _all_ project code.
* `make phpstan` to perform a static code analysis to find probable bugs.

On Linux or inside WSL, you can run 

`sudo apt-get install -y php-cli php-curl php-dom php-gd php-intl php-imagick php-mbstring php-memcached php-mysql php-simplexml php-pgsql php-soap php-zip php-xdebug`

followed by `php composer.phar install -o --ignore-platform-reqs`

to circumvent Docker (which can be slow) and run the above mentioned commands natively (see the `Makefile` for the actual commands used).