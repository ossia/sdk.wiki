# Windows (MSVC2019)

## Vagrantfile:
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "gusztavvargadr/windows-10"
  config.vm.box_version = "2004.0.2006"
end
```

## Set-up commands
```
vagrant up
vagrant ssh

cinst -y visualstudio2019buildtools
cinst -y visualstudio2019-workload-vctools 
cinst -y cmake
cinst -y git

set PATH=%PATH%;c:\Program Files\Git\bin;c:\Program Files\CMake\bin
```

# macOS

## Vagrantfile
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ramsey/macos-catalina"
  config.vm.box_version = "1.0.0"
  config.vm.synced_folder ".", "/vagrant", disabled: true
end
```

## Patch
```bash
#!/bin/bash
VMNAME="$1"
vboxmanage modifyvm ${VMNAME} --cpuidset 00000001 000106e5 00100800 0098e3fd bfebfbff
VBoxManage setextradata ${VMNAME} "VBoxInternal/Devices/efi/0/Config/DmiSystemProduct" "iMac11,3"
VBoxManage setextradata ${VMNAME} "VBoxInternal/Devices/efi/0/Config/DmiSystemVersion" "1.0"
VBoxManage setextradata ${VMNAME} "VBoxInternal/Devices/efi/0/Config/DmiBoardProduct" "Iloveapple"
VBoxManage setextradata ${VMNAME} "VBoxInternal/Devices/smc/0/Config/DeviceKey" "ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc"
VBoxManage setextradata ${VMNAME} "VBoxInternal/Devices/smc/0/Config/GetKeyFromRealSMC" 1
```

## Download

Fetch the command line tools 11.5 (at least) from there: 
https://developer.apple.com/download/more/

## Commands
```bash
vagrant up

## apply patch there : 
# 1. fetch VM name with: 
vboxmanage list vms

# 2. : (by replacing the name with the one you got:)
./patch.sh macos_default_1596650674734_33041 

vagrant up
vagrant ssh

scp $YOUR_COMPUTER:/home/jcelerier/Command_Line_Tools_for_Xcode_11.5.dmg .
hdiutil attach Command_Line_Tools_for_Xcode_11.5.dmg

sudo installer -pkg "/Volumes/Command Line Developer Tools/Command Line Tools.pkg" -target /

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew install cmake
```
