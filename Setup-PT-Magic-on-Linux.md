**Important: Please do not install PTMagic if you are already running Profit Trailer Feeder. Both tools write to your bot.PROPERTIES files and there may be side effects.**

### Other Guides

**Neomelb** created a posting that has instructions on how to setup PT Magic on Ubuntu in _Chinese_ [here](https://steemit.com/ptmagic/@neomelb/ubuntu-linux-ptmagic-profittrailer) and **Nidkil** in English [here](http://nidkil.me/2018/02/19/pt-magic-setup-on-ubuntu-17-10/).

**A Rasberry Pi Thread** See [here](https://github.com/Heler554/ProfitTrailer/wiki/PTMagic-on-Raspberry-Pi).

## Quick Start
To run PTMagic on a Linux server you have to install Microsoft .NET. The steps and commands are slightly different for each Linux distribution, so you need to find the instructions that are right for your Linux flavour.

### Download and setup .Net 10

`sudo apt install -y aspnetcore-runtime-10.0`

Or go to https://dotnet.microsoft.com/en-us/download/dotnet/10.0 to download. You'll need:
- .NET Desktop Runtime
- ASP.NET Core Runtime

Verify both required runtimes (Microsoft.NETCore.App & Microsoft.AspNetCore.App) are available:

`dotnet --list-runtimes`

You shouldn't need to reboot.

### Setup PTMagic
1. Create the installation directory: 
`sudo mkdir -p /var/opt/PTMagic`

2. Set directory ownership: 
`sudo chown -R "$USER:$(id -gn)" /var/opt/PTMagic`

3. Run the updater from Github which installs to `/var/opt/ptmagic` by default
`curl -fsSL https://raw.githubusercontent.com/PTMagicians/PTMagic/master/install-linux.sh | sudo bash`

(for a custom directory, change `sudo bash` to `sudo bash -s -- /yourpath/yourdirectory`)

### Configure PT Magic
If this is a new installation the default files `settings.analyzer.json`, `settings.general.json`, and `/_presets/Default` will be moved into the main folder.  If you are updating, all your settings files will remain intact.  

After installing, proceed with the [setup guide](https://github.com/PTMagicians/PT-Magic/wiki/Setup-Guide) to understand how to configure your installation.  You can use [nano](https://www.nano-editor.org/download.php) to edit your configuration files via SSH, or edit them elsewhere and move them to your server.

To start the PTMagic application
`cd /var/opt/ptmagic && dotnet PTMagic.dll`

To start the monitor
`cd /var/opt/ptmagic && dotnet Monitor/Monitor.dll`

If something is not working as expected please have a look at our [Post-Install Checklist](https://github.com/PTMagicians/PT-Magic/wiki/Post-Install-Checklist) and other wiki pages.


### Automate startup with PM2

1. Install npm and PM2

```bash
sudo apt install -y nodejs npm
sudo npm install -g pm2
```

2. Create a JSON file for PM2

Navigate to your PTMagic installation directory:

```bash
cd /var/opt/ptmagic
```

Create a PM2 startup file for PTMagic Core:

```bash
nano pm2-PTM-core.json
```

Copy and paste the following:

```json
{
  "apps": [{
    "name": "ptm-core",
    "cwd": "/var/opt/ptmagic",
    "script": "PTMagic.dll",
    "exec_interpreter": "dotnet",
    "exec_mode": "fork",
    "autorestart": true
  }]
}
```

Create a PM2 startup file for the Monitor:

```bash
nano pm2-PTM-monitor.json
```

Copy and paste the following:

```json
{
  "apps": [{
    "name": "ptm-monitor",
    "cwd": "/var/opt/ptmagic/Monitor",
    "script": "Monitor.dll",
    "exec_interpreter": "dotnet",
    "exec_mode": "fork",
    "autorestart": true
  }]
}
```

Replace `/var/opt/ptmagic` with your installation directory if different.

3. Start PTMagic and Monitor

```bash
pm2 start pm2-PTM-core.json
pm2 start pm2-PTM-monitor.json
```

4. Automate startup after reboot

```bash
pm2 startup
```

Run the command PM2 displays, then:

```bash
pm2 save
```

5. View logs

```bash
pm2 logs ptm-core
pm2 logs ptm-monitor
```