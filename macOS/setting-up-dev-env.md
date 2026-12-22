# General Notes: Software Installation

- software downloaded from the web (`.dmg` files)
    - install: drag the app to the Applications folder
    - verify checksum of downloaded file:
        - @ Terminal `shasum -a 256 <file-name>` : generate the SHA-256 checksum of the file
    - uninstall: drag the app from the Applications folder to the Trash / delete the app from the Applications folder
- software downloaded from the App Store
    - install: click the "Get" button in the App Store
    - uninstall: click the "X" button on the app icon in the Launchpad
- software installed via Homebrew: used for installing command-line tools and libraries -- `formulae`
    - install: `brew install <package-name>` 
    - uninstall: `brew uninstall <package-name>`
- software installed via Homebrew Cask: used for installing GUI applications and large binaries -- `casks`
    - install: `brew install --cask <package-name>` 
    - uninstall: `brew uninstall --cask <package-name>` 
- `XCode Select`: used for managing multiple versions of Xcode and command-line tools
  - `homewbrew` relies on the command-line tools provided by Xcode, so you may need to install them using `xcode-select --install` when setting up Homebrew for the first time
    


# Installing must have software

- `Google Chrome` 
    - download from the web 
- `Homebrew`
    ```bash
    # install
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
    - this script 
      - may ask for your password and will install `Xcode Command Line Tools` if they’re missing 
      - OR tell you to run `xcode-select --install`
      - At the end it prints commands you should run to add Homebrew to your shell environment
    ```bash
    # add Homebrew to your shell environment
    echo >> /Users/<USERNAME>/.zprofile
    echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/<USERNAME>/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv zsh)"

    # verify installation
    brew --version
    # optional health check
    brew doctor
    # update brew
    brew update
    # upgrade outdated formulae and casks
    brew upgrade
    # search
    brew search <PACKAGE-NAME>
    # list installed 
    brew list
    ```
    - this usually installs `git`, `python3`, and other command-line tools that are essential for development
- `Visual Studio Code` 
    - download from the web
    - OR `brew install --cask visual-studio-code`
    - install extensions: 
      - `Markdown All in One`, `Markdown Preview Enhanced`, `Markdown PDF`
      - `Git Graph`,`GitLens`
      - `Docker`, `Dev Containers`
      - `Rainbow CSV`, `Edit CSV`
- `iTerm2`
    - `brew install --cask iterm2`
- `starship`: cross-shell prompt;  a minimal, blazing-fast, and infinitely customizable prompt for any shell
  - better when adding screenshots to blogs, clean and clear terminal
  - https://starship.rs/guide/
  - Prerequisites: Install Fira Code Nerd Fonts
    - `brew install --cask font-fira-code-nerd-font`
  - Enable the Font in the Terminal
    - For iTerm2:
      - 1.	iTerm2 → Preferences/Settings (Cmd + ,).
      - 2.	→ Profiles tab → select the profile you want to configure(Default)
      - 3.	→ Text sub-tab → Font → Change Font
      - 4.	Search and select FiraCode Nerd Font 
      - 5.	Adjust the font size as needed 
    - For Terminal (Mac’s default terminal):
  		- 1.	Open Terminal and go to Preferences (or press Cmd + ,).
  		- 2.	Click on the profile you wish to modify (e.g., Basic, Pro, etc.).
      - 3.	Under the Text tab, click on the font dropdown menu next to Font.
      - 4.	Select FiraCode Nerd Font from the list.
      - 5.	Adjust the font size if needed.
  - Verify the Font
    - `ls -la`
  - Install Starship cross-shell prompt
    - `brew install starship`
  - Set up your shell to use Starship
    - Add the following to the end of `~/.zshrc`:
      ```sh
      eval "$(starship init zsh)"
      ```
- `Github Copilot CLI`
    - `brew install copilot-cli`
- `GCM: Git Credential Manager`
    - `brew install --cask git-credential-manager`
    - Setup git - [configure git and git signing](https://github.com/shadhini/daily-dev/blob/main/git-commands/signing-commits-and-git-configurations.md)
- `Claude Desktop App`
  - download from the web
  - Claude Code is built into the desktop app: 
- `Claude CLI`
  - [recommended method] `curl -fsSL https://claude.ai/install.sh | bash`
- `BetterDisplay`: a tool for managing multiple displays and their resolutions on macOS, especially useful for developers who use external monitors
  - download from the web
  - adds a menu bar icon for quick access to display settings and allows you to create custom resolutions, which can be helpful for testing responsive designs or optimizing screen real estate for development work
- `Freeplane`: a free, open-source software application designed for mind mapping
  - download from the web
  - desktop application
  - popular among developers, good quality PDF & image export options, side tree view 
  - have to manually sync the freeplane mind map folder with cloud storage (e.g., iCloud, Google Drive) to access mind maps across devices
  - alternative: `WiseMapping`
     - free and open-source 100% 
     - web based option works better with cloud storage, complex diagrams cannot be properly imported/exported between `Freeplane` and `WiseMapping`
     - not as popular as `Freeplane` at the moment (May 2026) and not sure about the security and privacy of the mindmaps created and stored on web-based tool
     - good quality PDF & image export options
     - Desktop application cannot be installed on Apple Silicon Macs due to Security check failure
- `python`
  - `brew install python@3.11`
  - `python3.11`: opens python 3.11 interpreter
  - `brew install uv`: a tool for managing multiple Python versions and virtual environments, useful for developers who need to test their code across different Python versions
- `Docker Desktop`
  - download from the web: download the Apple Silicon version
  - prerequisites: 
    - @terminal: `softwareupdate --install-rosetta --agree-to-license`
    - Docker requires `Rosetta` because some of its internal helper tools are still built for Intel chips, and it uses `Rosetta` to allow you to run Intel-based containers alongside native ones. It essentially acts as a compatibility bridge to ensure all features and images work seamlessly on Apple Silicon.
  - post-installation: 
    - if `Docker Desktop` > `General` > `"Configure shell completions"` gives an error or warning
      - `mkdir -p ~/.zsh/completions` and try installing completions again via `Docker Desktop` > `General` > `"Configure shell completions"` 
      - [not necessary] `docker completion zsh > ~/.zsh/completions/_docker`
      - [not necessary] `vim ~/.zshrc` and add lines: `fpath=(~/.zsh/completions $fpath)`, `autoload -Uz compinit && compinit`
      - [not necessary] `source ~/.zshrc`
- `PyCharm`
    - download from the web: professional version
    - plugins: `Github Copilot`, `Waka Time`, `Makefile Language`, `Mermaid`, ~~`Shellcheck`~~, `Claude Code [Beta]` by Anthropic PBC for using claude CLI at project directory, `SonarQube` (SonarLint previous version of SonarQube) for static code analysis
    - inline completions without Github Copilot
      - Use Built-In Local Completion (Free)
        - `Settings` > `Editor` > `General` > `Code Completion` > `Inline` >
           check `Enable inline completion using language models` > select `Local`
        - This uses PyCharm's bundled local model completely free, leaving your AI Assistant / Junie settings untouched
      - Use a CLI Bridge Plugin (Uses Your Claude Pro/GPT Plus Subscription). 
        - to get Claude or GPT inline suggestions using the subscription you already pay for 
        - [not popular] install `Claudex Autocomplete` or `Claude/Codex Sub Autocomplete` from the Marketplace
        - these plugins bypass the API key requirement by routing requests through the authenticated claude or codex CLI on your machine
- `Zoom` 
  - download from the web
- `Google Drive`: only if you sync your local files/folders with Google Drive
  - download from the web
- `DBeaver`: cross platform database management tool
  - `brew install --cask dbeaver-community`
- `mysql`: install mysql server
  - `brew install mysql`
  - `brew services start mysql`
  - `mysql_secure_installation`: run this command to set the root password and secure your MySQL installation after installing the server
  - Start MySQL server: `brew services start mysql`
  - Stop MySQL server: `brew services stop mysql`
- `git lfs`: Git Large File Storage for managing large files in git repositories
  - `brew install git-lfs`
- `git-filter-repo`: tool for rewriting git history, often used in conjunction with git lfs to remove large files from git history
  - `brew install git-filter-repo`
- `p7zip`: command-line utility for handling 7z archives, which is useful for compressing and decompressing files in a more efficient format than zip
  - `brew install p7zip`


# MSI wide screen monitor over HDMI settings:

MSI OSD (On-Screen Display) Menu:
- Settings
  - Input Source
    - HDMI: select this to use the HDMI input for your monitor
    - AutoScan: off
  - Power Button: Standby
  - Eco Mode: off
  - Adaptive Sync: on
  - HDMI CEC: off
  - User Mode / sRGB Mode
