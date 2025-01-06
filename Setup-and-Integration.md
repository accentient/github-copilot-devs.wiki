# Setup and Integration
GitHub Copilot operates as an online service, requiring an active internet connection to function. It cannot be installed as a standalone application on your local machine. To access GitHub Copilot, you'll need to install the GitHub Copilot extension within your preferred code editor. This extension enables two primary services:  

- Code Suggestions: AI-driven recommendations for code snippets and functions.  
- Chat Functionality: Interactive conversations for guidance and problem-solving.  

Not all editors support both services.

## Supported Code Editors
GitHub Copilot integrates seamlessly with the following editors:

- Visual Studio Code
- Visual Studio
- JetBrains IDEs
- VIM/NeoVIM 
- Azure Data Studio

### Visual Studio Code

1. Install the GitHub Copilot extension:
   - Open Visual Studio Code.
   - Go to the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of the window.
   - Search for "GitHub Copilot".
   - Click "Install" on the GitHub Copilot extension.

2. Sign in to GitHub:
   - After installation, you will be prompted to sign in to GitHub.
   - Follow the prompts to authenticate with your GitHub account.

3. Start using GitHub Copilot:
   - Open a file and start coding. GitHub Copilot will provide suggestions as you type.

### Visual Studio
1. Install the GitHub Copilot extension:
   - Open Visual Studio.
   - Go to Extensions > Manage Extensions.
   - Search for "GitHub Copilot".
   - Click "Download" and install the extension.
2. Sign in to GitHub:
   - After installation, you will be prompted to sign in to GitHub.
   - Follow the prompts to authenticate with your GitHub account.
3. Start using GitHub Copilot:
   - Open a file and start coding. GitHub Copilot will provide suggestions as you type.

### JetBrains IDEs (IntelliJ IDEA, PyCharm, WebStorm, etc.)
1. Install the GitHub Copilot plugin:
   - Open your JetBrains IDE.
   - Go to File > Settings (or Preferences on macOS) > Plugins.
   - Search for "GitHub Copilot".
   - Click "Install" on the GitHub Copilot plugin.
2. Sign in to GitHub:
   - After installation, you will be prompted to sign in to GitHub.
   - Follow the prompts to authenticate with your GitHub account.
3. Start using GitHub Copilot:
   - Open a file and start coding. GitHub Copilot will provide suggestions as you type.

### Neovim
1. Install the GitHub Copilot plugin:
   - Use a plugin manager like `vim-plug` to install the plugin.
   - Add the following line to your `init.vim` or `init.lua`:
     ```vim
     Plug 'github/copilot.vim'
     ```
2. Install the plugin:
   - Run `:PlugInstall` in Neovim.
3. Sign in to GitHub:
   - Run `:Copilot setup` and follow the prompts to authenticate with your GitHub account.
4. Start using GitHub Copilot:
   - Open a file and start coding. GitHub Copilot will provide suggestions as you type.

### Azure Data Studio
1. Install the GitHub Copilot extension:
   - Open Azure Data Studio.
   - Go to the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of the window.
   - Search for "GitHub Copilot".
   - Click "Install" on the GitHub Copilot extension.
2. Sign in to GitHub:
   - After installation, you will be prompted to sign in to GitHub.
   - Follow the prompts to authenticate with your GitHub account.
3. Start using GitHub Copilot:
   - Open a file and start coding. GitHub Copilot will provide suggestions as you type.