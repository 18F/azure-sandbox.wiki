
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
container=powershell
az storage container create --fail-on-exist --account-name $account \
  -n $container
az storage blob upload --account-name $account \
 -c $container -f $module -n $module
```

Generate 24h read-only token
```
expiry=$(gdate -d '2 hours' -Iminutes -u | sed 's/+00:00/Z/')
token=$(az storage container generate-sas \
  -n powershell --account-name $account --permissions r --expiry "$expiry")
token_url=$(echo https://$account.blob.core.usgovcloudapi.net/$container/$module?$token |
   sed -e 's/"//g')

echo $token
echo $token_url
```

On client, one of several ways:

1. get an AccessKey from https:\\portal.azure.us, then use that key to establish context:
```
$ctx=New-AzureStorageContext $account -Endpoint "core.usgovcloudapi.net"
Get-AzureStorageBlobContent -Blob $module -Container $container -Destination . -Context $ctx
```

2. Use the SASToken for context:
```
$ctx=New-AzureStorageContext $account -Endpoint "core.usgovcloudapi.net" -SasToken $token
Get-AzureStorageBlobContent -Blob $module -Container $container -Destination . -Context $ctx
```
