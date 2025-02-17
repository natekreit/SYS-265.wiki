# Description
Basics with Git

# Commands
## Preping your machine
1. sudo apt install git
2. Clone your repository
* git clone https://github.com/natekreit/SYS-265
3. Create a directory for the machine you are on
* mkdir SYS-265/docker01
* cd SYS-265/docker01
4. Create README.md file
* echo "docker01 configuration" >> README.md
5. git add .
6. git status
7. git config user.email [email]
8. git config user.name [username]
9. git commit -m "added a readme"

## Generate Personal Access Token (PAT)
* This is used instead of your password.
1. Go to https://github.com/settings/tokens
2. Generate a new token