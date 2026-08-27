```
%LOCALAPPDATA%\Packages\MSTeams_8wekyb3d8bbwe
%LOCALAPPDATA%\Google\Chrome\User Data\Default\Service Worker\CacheStorage
%USERPROFILE%\AppData\Local\Microsoft\Team Foundation
%USERPROFILE%\AppData\Local\Microsoft\VisualStudio\
%USERPROFILE%\AppData\Local\Microsoft\VisualStudio
%USERPROFILE%\AppData\Local\Microsoft\VSCommon
%USERPROFILE%\AppData\Local\Temp
%LOCALAPPDATA%\npm-cache\_logs
%appdata%\Microsoft\Teams\Cache
%USERPROFILE%
C:\Program Files (x86)\Microsoft SDKs\Azure\Storage Emulator\
%appdata%\Microsoft\Teams
%appdata%
C:\Users\KSARKAR\AppData\Local\Google\Chrome\User Data\Default\Service Worker\CacheStorage
C:\Users\KSARKAR\AppData\Local\Google\Chrome\User Data\Default\Service Worker\CacheStorage
%USERPROFILE%\AppData\Local\Packages\MSTeams_8wekyb3d8bbwe
%appdata%\npm-cache
C:\Users\KSARKAR\AppData\Roaming\npm-cache\
C:\Users\KSARKAR\AppData\Roaming\npm-cache\_logs\2024-02-06T17_03_47_876Z-debug.log
C:\Users\KSARKAR\AppData\Local\.IdentityService
C:\Users\KSARKAR\AppData\Local\npm-cache\_logs
```

***

```
login:	ssh ksarkar@132.220.218.4 
drive:	df -hT
create text file :	echo "text2" > text2.txt
get inside directory:	ls -l
```
```
root: sudo su -
system update: apt-get update
```
```
git config --global user.email "kaushik89sarkar@gmail.com"
git config --global user.name "ksarkar-devops"
git push
```

***

```
cls
# Set variables
$location="eastus"
$resourceGroup="MyResourceGroup"
$vnetName="MyVNet"
$subnetName="MySubnet"
$addressPrefix="10.0.0.0/16"
$subnetPrefix="10.0.0.0/24"
$vmName="MyWindowsVM"
$adminUser="azureuser"
$adminPassword="P@ssw0rd1234!"  # Make sure it meets Azure's password complexity rules

az group create --name $resourceGroup --location $location

az network vnet create --resource-group $resourceGroup --name $vnetName --address-prefix $addressPrefix --subnet-name $subnetName --subnet-prefix $subnetPrefix

az network public-ip create --resource-group $resourceGroup --name ${vmName}PublicIP

az network nic create --resource-group $resourceGroup --name ${vmName}NIC --vnet-name $vnetName --subnet $subnetName --public-ip-address ${vmName}PublicIP

az vm create --resource-group $resourceGroup --name $vmName --nics ${vmName}NIC --image Win2022Datacenter --admin-username $adminUser --admin-password $adminPassword --size Standard_DS1_v2 --no-wait

az vm open-port --resource-group $resourceGroup --name $vmName --port 3389
```

***

```
git clone --mirror https://volvocargroup1.visualstudio.com/Personal%20Products/_git/company-communicator
cd company-communicator.git

git remote set-url origin https://github.com/volvo-cars/Alerts-Creator.git
git push --mirror
```

***

```
az aks update \
  --name kube-cluster \
  --resource-group rg \
  --attach-acr ksarkar23987  
  
kubectl delete pods -l app=java-app -n default
```

***