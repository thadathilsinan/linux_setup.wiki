## Introduction
By default in most cases the default shell for the user will be 'bash'.
We can change this into any other shell which has more features like fish, zsh, etc.

## How to change shell?
Before changing the shell, we have to install the new shell binary. We can use our distro package managers to do this.
```bash
yay -S fish
```

Then we have to identify the current location of the shell binary for which we need to switch to. 

```bash
which fish
```

Finally change the shell using the '**chsh**' (Change shell) command and in the prompt, enter the location of the shell found in the previous step

```bash
sudo chsh
```
