
Fetch https://www.powershellgallery.com/packages/AzureRM/3.6.0 with

```
pkg="AzureRM"
ver="3.6.0"
module=$pkg.$ver.nupkg

curl -L -o $module https://www.powershellgallery.com/api/v2/package/$pkg/$ver
```

upload

```
account=ourdevinstallfilesva
az storage container create --fail-on-exist --account-name $account \
  -n powershell
az storage blob upload --account-name $account \
 -c powershell -f $module -n $module
```

Generate 24h read-only token

```
expiry=$(gdate -d '2 hours' -Iminutes -u | sed 's/+00:00/Z/')
token=$(az storage container generate-sas \
  -n powershell --account-name $account --permissions r --expiry "$expiry")
token_url=$(echo https://$account.blob.core.usgovcloudapi.net/$container/$module?$token |
   sed -e 's/"//g')
echo $token_url
```
