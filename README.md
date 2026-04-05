<h1 align="center">
    <br>
    <a href="https://easyappointments.org">
        <img src="https://raw.githubusercontent.com/alextselegidis/easyappointments/develop/logo.png" alt="Easy!Appointments" width="150">
    </a>
    <br>
    Easy!Appointments
    <br>
</h1>

<br>

<h4 align="center">
    A powerful Open Source Appointment Scheduler that can be installed on your server. 
</h4>

<p align="center">
  <img alt="GitHub" src="https://img.shields.io/github/license/alextselegidis/easyappointments?style=for-the-badge">
  <img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/alextselegidis/easyappointments?style=for-the-badge">
  <img alt="GitHub All Releases" src="https://img.shields.io/github/downloads/alextselegidis/easyappointments/total?style=for-the-badge">
  <a href="https://discord.com/invite/UeeSkaw">
    <img alt="Chat On Discord" src="https://img.shields.io/badge/chat-on%20discord-7289da?style=for-the-badge&logo=discord&logoColor=white">
  </a>
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#setup">Setup</a> •
  <a href="#installation">Installation</a> •
  <a href="#license">License</a>
</p>

![screenshot](screenshot.png)

## About

**Easy!Appointments** is a highly customizable web application that allows customers to book appointments with you
via a sophisticated web interface. Moreover, it provides the ability to sync your data with Google Calendar so you can
use them with other services. It is an open source project that you can download and install **even for commercial use**.
Easy!Appointments will run smoothly with your existing website as it can be installed in a single folder of the
server and of course share an existing database.

## Features

The application is designed to be flexible enough so that it can handle any enterprise work flow.

-   Customers and appointments management.
-   Services and providers organization.
-   Working plan and booking rules.
-   Google Calendar synchronization.
-   Email notifications system.
-   Self hosted installation.
-   Translated user interface.
-   User community support.

## Setup

To clone and run this application, you'll need [Git](https://git-scm.com), [Node.js](https://nodejs.org/en/download/) (which comes with [npm](http://npmjs.com)) and [Composer](https://getcomposer.org) installed on your computer. From your command line:

```bash
# Clone this repository
$ git clone https://github.com/alextselegidis/easyappointments.git

# Go into the repository
$ cd easyappointments

# Install dependencies
$ npm install && composer install

# Start the file watcher
$ npm start
```

Note: If you're using Linux Bash for Windows, [see this guide](https://www.howtogeek.com/261575/how-to-run-graphical-linux-desktop-applications-from-windows-10s-bash-shell/) or use `node` from the command prompt.

You can build the files by running `npm run build`. This command will bundle everything to a `build` directory.

## Windows Local Setup (Troubleshooting Guide)

This section documents a complete working setup on Windows, including the fixes required when Composer initially fails.

### 0. Fresh clone quickstart (copy/paste order)

Use this exact order on a fresh clone:

```powershell
git clone https://github.com/alextselegidis/easyappointments.git
cd easyappointments

# Create local config from template (if not already present)
if (!(Test-Path .\config.php)) { Copy-Item .\config-sample.php .\config.php }

# Install JS dependencies
npm install

# Install PHP dependencies (required on PHP 8.5.x)
.\composer install --ignore-platform-req=php+ --no-interaction --no-progress

# Start services
docker compose up -d
```

Then open:

-   `http://localhost:8081/`

Expected first-run behavior:

-   You should see the installation page if the app is not installed yet.
-   After completing installation, backend login is available at:
    -   `http://localhost:8081/index.php/user/login`

If you changed `config.php`, restart web services:

```powershell
docker compose restart php-fpm nginx
```

### 1. Prerequisites

Install or verify:

-   Git
-   Node.js + npm
-   PHP (CLI)
-   Docker Desktop (for the local stack)

Verify tools from PowerShell:

```powershell
php -v
npm -v
docker --version
```

### 2. Composer on Windows (when `composer` is not on PATH)

If `composer install` fails with `composer: The term 'composer' is not recognized...`, run Composer through the local wrapper in the repository:

```powershell
.\composer -V
```

If needed, you can also run:

```powershell
php composer.phar -V
```

### 3. Fix missing php.ini / extension configuration

When Composer setup reports missing php.ini or `extension_dir = "ext"` requirement:

1. Create a root php.ini from template (if missing), typically in Scoop PHP installs:
    - `C:\Users\<your-user>\scoop\apps\php\current\php.ini`
2. Ensure this setting exists:

```ini
extension_dir = "ext"
```

3. Enable required extensions in CLI php.ini:

```ini
extension=fileinfo
extension=gd
extension=zip
```

Check loaded config and modules:

```powershell
php --ini
php -m
```

### 4. Install dependencies

Run JS dependencies first:

```powershell
npm install
```

Then run Composer dependencies.

Important: with PHP 8.5.x, lock-file compatibility may fail for packages capped at PHP 8.4 (for example `ezyang/htmlpurifier` in this repo lock file). Use:

```powershell
.\composer install --ignore-platform-req=php+ --no-interaction --no-progress
```

This keeps all other platform checks and only ignores upper PHP version bounds.

### 5. Start the app with Docker

Start Docker Desktop, then:

```powershell
docker compose up -d
```

Optional verification:

```powershell
docker compose ps
```

Open the application at:

-   `http://localhost:8081/`

Notes:

-   In this repository, `docker-compose.yml` publishes Nginx as `8081:80`, so the app URL is `localhost:8081`.
-   `npm start` starts the asset watcher; it does not serve the PHP app.
-   If Docker commands fail with pipe/daemon errors on Windows, start Docker Desktop and wait until it reports "Engine running".

### 6. See PHP/HTML changes in browser

You do not need to rebuild the Docker image for view/template edits (for example changes in `application/views/pages/installation.php`). The project folder is mounted into containers, so file changes are reflected directly.

Typical workflow:

1. Save your file.
2. Hard refresh browser (`Ctrl+F5`).
3. If needed, restart services:

```powershell
docker compose restart php-fpm nginx
```

### 7. Common pitfalls

-   `docker compose ps` returns daemon/pipe errors:
    -   Docker Desktop is not running, or terminal lacks access.
-   Composer feels stuck:
    -   It may be extracting a large cached archive; enabling `extension=zip` usually improves this.
-   `composer install` without flags fails on PHP 8.5:
    -   Use `--ignore-platform-req=php+` or switch local PHP to 8.4.
-   You changed a file under `application/views/...` but cannot see the change:
    -   Use hard refresh (`Ctrl+F5`) and verify you are on the correct page (installation page is only shown before setup is completed).

## Installation

You will need to perform the following steps to install the application on your server:

-   Make sure that your server has Apache/Nginx, PHP (8.2+) and MySQL installed.
-   Create a new database (or use an existing one).
-   Copy the "easyappointments" source folder on your server.
-   Make sure that the "storage" directory is writable.
-   Rename the "config-sample.php" file to "config.php" and update its contents based on your environment.
-   Open the browser on the Easy!Appointments URL and follow the installation guide.

That's it! You can now use Easy!Appointments at your will.

You will find the latest release at [easyappointments.org](https://easyappointments.org).
If you have problems installing or configuring the application visit the
[official support group](https://groups.google.com/forum/#!forum/easy-appointments).
You can also report problems on the [issues page](https://github.com/alextselegidis/easyappointments/issues)
and help the development progress.

## License

Code Licensed Under [GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) | Content Under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

---

Website [alextselegidis.com](https://alextselegidis.com) &nbsp;&middot;&nbsp;
GitHub [alextselegidis](https://github.com/alextselegidis) &nbsp;&middot;&nbsp;
Twitter [@alextselegidis](https://twitter.com/AlexTselegidis)

###### More Projects On Github

###### ⇾ [Plainpad &middot; Self Hosted Note Taking App](https://github.com/alextselegidis/plainpad)

###### ⇾ [Questionful &middot; Web Questionnaires Made Easy](https://github.com/alextselegidis/questionful)

###### ⇾ [Integravy &middot; Service Orchestration At Your Fingertips](https://github.com/alextselegidis/integravy)
