# 💻PHPUnit Environment for WordPress Plugin🌐

Contents:

- [Tutorial](#tutorial)
- [Troubleshoot](#troubleshoot)
- [Quick reference](#quick-reference)

## Tutorial

### 1. Install Visual Studio Code and Docker Desktop

Download:

- [Visual Studio Code - Code Editing. Redefined](https://code.visualstudio.com/)
- [Docker Desktop for Mac and Windows | Docker](https://www.docker.com/products/docker-desktop)

### 2. Set up file sharing

To mount WordPress plugin project directory into environment container,
otherwise, you'll get error.

[![Open settings](images/img-docker-desktop-open-settings.png)](images/img-docker-desktop-open-settings.png)

[![Enable file sharing](images/img-docker-desktop-enable-file-sharing.png)](images/img-docker-desktop-enable-file-sharing.png)

cf. [Installation [Developing inside a Container using Visual Studio Code Remote Development]](https://code.visualstudio.com/docs/remote/containers#_installation)

### 3. Clone or download this repository

```console
git clone https://github.com/yukihiko-shinoda/docker-compose-phpunit-wordpress-plugin.git
```

### 4. Open Visual Studio Code on root directory

Enter into cloned directory and open Visual Studio Code.

Case when Windows GUI:

Right click margin of folder > Click [Open with Code]

[![Open Visual Studio Code on root directory](images/img-open-vscode-on-root-directory.png)](images/img-open-vscode-on-root-directory.png)

### 5. Install Remote Development extension

When open Visual Studio Code,
the notification dialog about extension recommendations will be presented.

Click [Install All] button. (Leave other dialog at once.)

[![Install Remote Development extension](images/img-vscode-install-remote-development-extension.png)](images/img-vscode-install-remote-development-extension.png)

### 6. Set environment variables

After finish to install extension, create .env file:

[![Create .env file](images/img-vscode-create-env-file.png)](images/img-vscode-create-env-file.png)

Then, edit ```.env``` to set ```PATH_TO_INDIVIDUAL_PLUGIN_DIRECTORY``` key.
Value should be the path to WordPress plugin project directory.

Ex:

```ini
PATH_TO_INDIVIDUAL_PLUGIN_DIRECTORY=../plugins/staticpress2019
```

Then, save file.

[![Edit .env file](images/img-vscode-edit-env-file.png)](images/img-vscode-edit-env-file.png)

### 7. Start environment

Click on the quick actions Status Bar item in the lower left corner,
then, click "Remote-Containers: Reopen in Container".

[![Reopen in Container](images/img-vscode-reopen-in-container.png)](images/img-vscode-reopen-in-container.png)

### 8. Open Workspace

Click [Open Workspace] button.

[![Open Workspace](images/img-vscode-open-workspace.png)](images/img-vscode-open-workspace.png)

Then, you can explore WordPress plugin project files and WordPress libraries, and when you open PHP file, code analysis process will start.

[![Opened Workspace](images/img-vscode-opened-workspace.png)](images/img-vscode-opened-workspace.png)

After finish code analysis, correct warnings for PHP code will be presented.

Let's open terminal.

[![Open Terminal](images/img-vscode-open-terminal.png)](images/img-vscode-open-terminal.png)

And then, you can execute PHPUnit and PHP_CodeSniffer.

[![Run PHPUnit](images/img-vscode-run-phpunit.png)](images/img-vscode-run-phpunit.png)

Type:

```console
phpunit
```

or:

```console
phpcs
```

and hit enter key, you'll get result.

[![Result of PHPUnit](images/img-vscode-result-phpunit.png)](images/img-vscode-result-phpunit.png)

## Troubleshoot

### Fail to restart environment

Before restart, remove database container.

```console
docker stop database && docker rm database
```

This is limitation since [install shell script](https://github.com/wp-cli/scaffold-command/blob/4814acbdf3d7af499530cc1ae1e82f3ed9f12674/templates/install-wp-tests.sh#L150) doesn't have idempotency.

<!-- markdownlint-disable no-trailing-punctuation -->
### How to test in legacy environment?
<!-- markdownlint-enable no-trailing-punctuation -->

Update .env file to comment in ```DOCKER_IMAGE_PHPUNIT``` and ```MYSQL_VERSION```

Ex:

```ini
DOCKER_IMAGE_PHPUNIT=futureys/phpunit-wordpress-plugin:4.3.22-php7.1.33-apache-buster
MYSQL_VERSION=5.6
```

You can choose image for legacy environment from repository [futureys/phpunit-wordpress-plugin](https://hub.docker.com/r/futureys/phpunit-wordpress-plugin) on Docker Hub.

If your required tag is not found, [write Issues to order image](https://github.com/yukihiko-shinoda/dockerfile-phpunit-wordpress-plugin/issues).

Order template:

- Which WordPress version you required
- Which PHP version you required
- Which MySQL version expected to work togather (if you know)
- Which WordPress plugin you are developing

Because images are built by matrix, from the perspective of development and build time cost, it's better to reduce kind of images as less as possible.

### PHPUnit nor PHP_CodeSniffer can't work well

Has plugin project been initialized?
Plugin project should have following files:

- .phpcs.xml.dist
- bin/install-wp-tests.sh
- phpunit.xml.dist
- tests/bootstrap.php

if these files don't exist, [initialize plugin project](https://github.com/yukihiko-shinoda/docker-compose-init-phpunit-wordpress-plugin) at first.

## Quick reference

cf. [Developing inside a Container using Visual Studio Code Remote Development](https://code.visualstudio.com/docs/remote/containers)
