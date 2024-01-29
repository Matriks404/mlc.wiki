1. Either:
   * Download a zip with the repository files by clicking green **Code** button and then clicking **Download ZIP** (simplest);

   * or use `git clone` command (recommended) in your operating system's console (recommended), note that you might need to install [git](https://git-scm.com/) first.

     * After making sure you have git installed you just need to enter following command in your console: `git clone https://github.com/Matriks404/mlc.git`

2. Build stylesheet using Sass:
	* On Windows get Sass [here](https://github.com/sass/dart-sass/releases/latest), then [add it to to your PATH](https://katiek2.github.io/path-doc/) and using command line interpreter go to `scripts/` directory and execute `.\Build.Windows.bat`.

	* On Unix-like operating systems (e.g. Linux, any BSD or macOS) install Sass using your package manager and using terminal go to `scripts/` directory and execute `./Build.Unix.sh`.

3. Run a web server on your local machine (or somewhere else) using any server software you like to use with this project's `site/` directory as a target location.

     * On Windows you can use [PHP built-in web server](https://windows.php.net/download#php-8.3). Select appropriate version and install it. Alternatively use anything else, as it should work with any HTTP server.

       * If you use PHP built-in server you can run script in the `scripts/` directory called `Run.Windows.bat`. By default it assumes your php binary is in `C:\php`, if you want to correct it, you can do that by editing the file in any text editor and changing value of `%site_dir%`. If you make any changes in the repository and want to contribute **DON'T FORGET TO NOT COMMIT THAT FILE BY MISTAKE!**

     * On Unix-like operating systems (e.g. Linux, any BSD or macOS) you can figure it out on your own.

4. Open `localhost:<port>` URL in your browser on local machine.

   * If you followed instructions for getting PHP installed on Windows, website is located at `localhost:8888`.

Website will also of course work for any device that is connected on your local network as long as you configured HTTP server properly and entered valid IP of your computer on other device's web browser (NOT `localhost`). If you use PHP built-in web server on Windows, this should work by default.