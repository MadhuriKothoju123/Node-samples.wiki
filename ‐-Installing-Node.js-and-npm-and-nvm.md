* Go to node js official website and Go to the [Node.js download page](https://nodejs.org/).
**Choose the version**
* LTS (Long Term Support): This is the recommended version for most users as it is stable and well-supported.
* Current: This version contains the latest features, but it may be less stable than the LTS version.

**we can get to know the versions of the node and npm using these commands**

![image](https://github.com/user-attachments/assets/7281b14f-5592-4d1a-9f7f-2f01f0df00b1)
* the long term support version is v22.11.01
* Want new features sooner? Get Node.js [v23.1.0](https://nodejs.org/dist/v23.1.0/node-v23.1.0-x64.msi)1 instead.
* when we install node js , npm automatically installed.
* Suppose if you want to update the npm to latest version we can use "npm install -g npm"

**installation of node js with chocolatey**
* Firstly we have to run the powershell as Administrator.
* then execute this command for " Set-ExecutionPolicy Bypass -Scope Process -Force". This temporarily allows PowerShell to run scripts for the installation.

![image](https://github.com/user-attachments/assets/30bd884e-269a-4942-ad6f-bbb025c94256)

* we have to install chocolatey
```
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

```
* we can verify the version 
```
choco -v

```
* then install the node js isong choco

```
choco install nodejs -y

```

**NVM(Node version manager)**
* can use Node Version Manager (nvm), a tool that allows you to install and switch between multiple versions of Node.js easily.
* Download the nvm-setup.exe installer for Windows from the official GitHub page:
[Download nvm for Windows](https://github.com/coreybutler/nvm-windows/releases)
**Install a Specific Node.js Version**
```
 nvm install <version>
nvm install 16
nvm list //This command will show all Node.js versions installed via nvm.
nvm use <version>
nvm alias default <version>
node -v
```
![image](https://github.com/user-attachments/assets/420986f1-9525-4812-9865-28144b702982)

```
Why Use nvm install <version>
Using nvm install <version> is beneficial because it:

Enables Multiple Versions: You can install and maintain multiple versions of Node.js on the same system, making it easy to switch between them.
Simplifies Testing: Developers can test their applications across different Node.js versions to ensure compatibility.
Manages Dependencies: Different projects may require different Node.js versions, so nvm allows you to match each project’s required Node.js version.
Keeps Up to Date: You can easily update to new versions without affecting projects that rely on older versions.
```
# package management 
![image](https://github.com/user-attachments/assets/6c5a3899-9d2d-4924-b33a-b55041fe43a7)





 
