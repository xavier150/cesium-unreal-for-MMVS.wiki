# Update the fork to the latest version

### Set Variables
Open a new PowerShell window for Engine preparation.
```powershell
$cesium_root = "M:\cesium-unreal-for-MMVS"
$target_branch = "v2.30.0"
$dev_branch = "mmvs_dev" # The development branch for MMVS updates.
```

### Clone and Prepare Repository
```powershell
# Create cesium root directory and navigate into it
mkdir -p $cesium_root
cd $cesium_root

# Clone the repository
git init
git remote add origin git@github.com:xavier150/UnrealEngine_MMVSBuild.git
git fetch origin $dev_branch --depth 1
git checkout -b $dev_branch FETCH_HEAD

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
git merge $target_branch
git status
```

### Case 1: No conflicts
```powershell
# Check the staged changes before committing
git diff --cached --check
git diff --cached --stat
git diff --cached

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
git diff --cached --check
git diff --cached --stat
git diff --cached

# Commit and push the resolved changes
git commit -m "Merge tag '$target_branch' into $dev_branch"
git push origin $dev_branch
git status
```