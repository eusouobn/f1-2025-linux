Bypass to run F1 25 on Linux.

Place the "bypass.exe" file in the same folder as the "F1_25.exe" file.
By default:
~/.local/share/Steam/steamapps/common/F1 25/

Then use the following Launch Options:

echo "%command%" & VKD3D_SHADER_CACHE_PATH=0 "${STEAM_COMPAT_TOOL_PATHS%:*}"/proton run "$PWD/bypass.exe" & sleep 3; VKD3D_SHADER_CACHE_PATH=0 "${STEAM_COMPAT_TOOL_PATHS%:*}"/proton run "$PWD/F1_25.exe"; pkill "F1_25.exe"
