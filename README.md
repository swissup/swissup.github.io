# Swissup Docs

[docs.swissuplabs.com](https://docs.swissuplabs.com/)

## Requirements

 -  Ruby and ruby-dev
 -  Node.js and NPM

## Installation

```bash
git clone git@github.com:swissup/swissup.github.io.git && cd swissup.github.io

# Install bundler is you don't have it
gem install bundler

# Install dependencies
bundle install && npm install
```

## Updating

```bash
git pull && bundle install && npm install
```

## Running

With Gulp:

```bash
gulp
```

Without Gulp:

```bash
bundle exec jekyll serve --livereload --incremental
```

## Windows (WSL)

Run every command in the WSL terminal, not in PowerShell.

1. System packages:

    ```bash
    sudo apt update && sudo apt install -y ruby-full build-essential zlib1g-dev git python3
    ```

2. Install gems into your home folder (no `sudo` needed):

    ```bash
    echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
    echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
    source ~/.bashrc
    ```

3. Install Node.js inside WSL with [nvm](https://github.com/nvm-sh/nvm).
   If Node.js is installed on Windows, WSL picks up the Windows `npm`
   (`/mnt/c/...`) and `npm install` fails with `UNC paths are not supported`.

    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    # open a new terminal, then:
    nvm install 20 && nvm alias default 20
    which node npm   # both must point to ~/.nvm/..., not /mnt/c/...
    ```

4. Clone the repository into the Linux filesystem (`~/...`, not `/mnt/c/...`),
   then follow [Installation](#installation).

5. If `npm install` fails on `node-sass`, install without build scripts.
   Gulp uses `sass`, not `node-sass`:

    ```bash
    npm install --ignore-scripts
    ```

6. Run Jekyll and open http://localhost:4000 in your Windows browser:

    ```bash
    bundle exec jekyll serve --livereload --incremental
    ```

    Rebuild JS/CSS after you change `js/` or `css/`:

    ```bash
    npx gulp assets
    ```

Troubleshooting:

 -  `npm install` was already run with the Windows `npm`: delete `node_modules`
    (`rm -rf node_modules`) and run it again.
 -  Changes are not picked up: add `--force_polling` to `jekyll serve`.
 -  `deprecated`, `Ruby Sass has reached end-of-life`, and `RubyZip 3.0` warnings
    are safe to ignore.
