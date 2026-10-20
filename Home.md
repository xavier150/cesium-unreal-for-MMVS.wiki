# Branches
`mmvs_dev` - The development branch for MMVS updates.


# Update the fork to the latest version

### Set Variables
Open a new PowerShell window for Engine preparation.
```powershell
$cesium_root = "M:\cesium-unreal-for-MMVS"
```

### Add Upstream Remote
```powershell
cd $cesium_root
git remote add upstream git@github.com:CesiumGS/cesium-unreal.git
git remote -v
git fetch upstream --tags # This can take some time because Unreal Engine Repository is large.
```