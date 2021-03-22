# LoadKeyboardLayout()

## Official documentation

https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-loadkeyboardlayouta

https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-loadkeyboardlayoutw

## Purpose

Loads the layout, making it appear in the language bar.

Please note that:

1. The layout does not appear in `Settings` -> `Time & language` -> `Language` -> `<language>`.  
   To remove it you can either:
   - Call [UnloadKeyboardLayout()](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-unloadkeyboardlayout).
   - Log out and log in again.
   - Restart Windows.
3. The layout is not loaded automatically on next boot/login, you have to call [InstallLayoutOrTip()](#installlayoutortip) to achieve that behavior.

## Remarks

Undocumented return value: 0 in case of failure.

Ongoing investigation: https://github.com/MicrosoftDocs/sdk-api/pull/711

# InstallLayoutOrTip()

## Official documentation

https://docs.microsoft.com/en-us/windows/win32/tsf/installlayoutortip

## Purpose

Makes the layout available permanently (i.e. automatically loaded at boot/login).

As a result, the layout also appears in `Settings` -> `Time & language` -> `Language` -> `<language>`.

Please note that this function does not load the layout, thus it doesn't appear in the language bar until:
- You call [LoadKeyboardLayout()](#loadkeyboardlayout).
- Windows loads it automatically.

## Remarks

Has to be imported manually.

# InstallInputLayout()

## Signature

```c
WINAPI BOOL InstallInputLayout(LCID Language, DWORD KLID, BOOL Load, PVOID Unused, BOOL DefaultUser, BOOL Unknown);
```

## Parameters

**Language**: The language the layout should be installed for. Example: `0x0409`

**KLID**: The input locale identifier. Example: `0xa0000409`

**Load**: Load the layout once installed.

**DefaultUser**: Alter `HKEY_USERS\.DEFAULT\Keyboard Layout` instead of `HKEY_CURRENT_USER\Keyboard Layout`.

**Unknown**: MSKLC sets it to `FALSE`. The value is passed to `UpdateDefaultHotKey()`, which seems to use it to decide how the hotkey to toggle the layout is set.

## Purpose

[InstallLayoutOrTip()](#installlayoutortip) + [LoadKeyboardLayout()](#loadkeyboardlayout)

## Remarks

- MSI packages built by MSKLC use it as fallback for [InstallLayoutOrTip()](#installlayoutortip).
- Has to be imported manually from `input.dll`, ordinal 102.

# UnInstallInputLayout()

## Signature

```c
WINAPI BOOL UnInstallInputLayout(LCID Language, DWORD KLID, BOOL DefaultUser);
```

## Parameters

**Language**: The language the layout should be uninstalled for. Example: `0x0409`

**KLID**: The input locale identifier. Example: `0xa0000409`

**DefaultUser**: Alter `HKEY_USERS\.DEFAULT\Keyboard Layout` instead of `HKEY_CURRENT_USER\Keyboard Layout`.

## Purpose

[InstallLayoutOrTip()](#installlayoutortip) + [UnloadKeyboardLayout()](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-unloadkeyboardlayout)

## Remarks

- MSI packages built by MSKLC use it as fallback for [InstallLayoutOrTip()](#installlayoutortip).
- Has to be imported manually from `input.dll`, ordinal 103.