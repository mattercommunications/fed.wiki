# Homebrew

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

# Git

```
$ brew install git
```

Generate an SSH key:

```
$ ssh-keygen
$ ~/.ssh/id_rsa.pub
```

Copy and paste to GitHub profile (Settings -> SSH & GPG Keys -> 'New SSH Key').

# Composer

The instructions can be found [here](https://getcomposer.org/download/).

After installing, move `composer.phar` file to the `bin` directory and adjust the permissions:

```
$ mv composer.phar /usr/local/bin/composer
$ chmod +x /usr/local/bin/composer
```

Verify that Composer is installed correctly:

```
$ composer -V
```

# Yarn

```
$ brew install yarn
```

# Prepros

Download from [here](https://prepros.io/downloads). Follow the installation instructions.

# MAMP Pro

Download from [here](https://www.mamp.info/en/downloads/). Follow the installation instructions.

# Text Editor(s)

We recommend [Visual Studio Code](https://code.visualstudio.com/download) or [Atom](https://atom.io/).

# WAVE Accessibility Evaluation Tool

Download the browser extension(s) from [here](https://wave.webaim.org/extension/).