# Update the fork to the latest version

### Set Variables
Open a new PowerShell window for Engine preparation.
```powershell
$cesium_root = "M:\cesium-unreal-for-MMVS"
$target_branch = "v2.32.0"
$dev_branch = "mmvs_dev" # The development branch for MMVS updates.
```

### Clone and Prepare Repository
```powershell
# Create cesium root directory and navigate into it
mkdir -p $cesium_root
cd $cesium_root

# Clone the repository
git clone --branch $dev_branch git@github.com:xavier150/UnrealEngine_MMVSBuild.git $cesium_root

# Check that the working tree is clean
git status
```

### Check the fork status
```powershell
git log -1 --format="%H%n%s"
git remote -v
```

### Add Upstream Remote
```powershell
cd $cesium_root
git remote add upstream git@github.com:CesiumGS/cesium-unreal.git
git remote -v
git fetch upstream
```

# Merge
## Apply merge and check status

```powershell
# Merge the target branch into the current branch keeping the fork changes
git merge $target_branch #To escape Vim: Press Esc, then type :wq and hit Enter
git status
```

### Case 1: No conflicts
```powershell
# Check the staged changes before committing
git diff --stat "$target_branch..$dev_branch"

# Push the resolved changes
git push origin $dev_branch
git status
```

### Case 2: Conflicts occur
Fix potential conflicts after applying the merge.

```powershell
# Add after resolving conflicts.
git add .
git status

# Check the staged changes before committing
git diff --stat "$target_branch..$dev_branch"

# Commit and push the resolved changes
git commit -m "Merge tag '$target_branch' into $dev_branch"
git push origin $dev_branch
git status
```