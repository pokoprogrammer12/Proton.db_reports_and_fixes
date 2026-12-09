# swkotor.ini modification and installing drivers

Original problem: After character creation, my screen started displaying red and yellow pixel distortions.

**Solution:** One modification in the game configuration file and installing Vulkan drivers.

### Changing Frame Buffer from 1 to 0

Steam → Game Properties → Installed Files → Browse
Located `swkotor.ini` in the game folder:
`/home/my_name/.local/share/Steam/steamapps/common/swkotor/swkotor.ini`

Under `[Graphics Options]`, changed:
```ini
Frame Buffer = 0
```

**IMPORTANT: DO NOT verify Steam files!** This will restore the original values in the configuration file.

### Installing drivers

`vulkaninfo --summary` → A lot of errors.
`ls /usr/share/vulkan/icd.d/` → Only the NVIDIA `.json` file was present.

**Quick fix:**
```bash
sudo pacman -S vulkan-intel lib32-vulkan-intel
```

**After installation:**
`vulkaninfo --summary` → Now shows Vulkan driver information.
`ls /usr/share/vulkan/icd.d/` → Now also shows the Intel `.json` file.