# TR-181: Device.WiFi.SSID.{i}.Private.<NewParam> — implementation notes

This repository’s TR-181 Wi-Fi DM implementation (DML) handles `Device.WiFi.SSID.{i}.` parameters via the functions:

- `SSID_GetParamBoolValue()` / `SSID_GetParamIntValue()` / `SSID_GetParamUlongValue()` / `SSID_GetParamStringValue()`
- `SSID_SetParamBoolValue()` / `SSID_SetParamIntValue()` / `SSID_SetParamUlongValue()` / `SSID_SetParamStringValue()`

located in:

- `source/TR-181/ml/cosa_wifi_dml.c`

## What is missing to complete the requested change

The request says “add a new TR-181 DM element/parameter under `Device.WiFi.SSID.X.Private`”, but it does **not** specify:

1) The exact parameter name (e.g. `Device.WiFi.SSID.{i}.Private.Foo`)
2) The data type (bool / int / ulong / string)
3) The backing storage/source of truth:
   - HAL field (e.g. `wifi_vap_info_t`)
   - PSM parameter
   - OVSDB schema
   - runtime-only in-memory state
4) Whether it should be persistent across reboots
5) Any validation rules / allowed values

Without this, adding code would be guesswork and likely incorrect.

## How to implement once parameter details are known

### A) Add get handling
In `source/TR-181/ml/cosa_wifi_dml.c`, locate the appropriate SSID getter based on type:

- Bool: `SSID_GetParamBoolValue()`
- Ulong: `SSID_GetParamUlongValue()`
- String: `SSID_GetParamStringValue()`

Then add:

```c
if (strcmp(ParamName, "Private.<NewParam>") == 0) {
    // retrieve value from desired backend (HAL/PSM/OVSDB)
    // *pBool / *puLong / pValue
    return TRUE; // or 0 for string success
}
```

Note: this codebase uses `ParamName` as the leaf name relative to the object; sub-objects are often represented as dotted names (e.g. `"X_RDKCENTRAL-COM_..."` patterns). If `SSID.{i}.Private` is represented as a separate DML object in your generated XML, there may be a dedicated handler; however, in the current inspected code, SSID-specific dispatch is in the `SSID_*` functions.

### B) Add set handling
In `SSID_SetParamBoolValue()` / `SSID_SetParamStringValue()` etc., add:

```c
if (strcmp(ParamName, "Private.<NewParam>") == 0) {
    // validate new value
    // update backing store
    // mark changed flags if needed: pWifiSsid->bSsidChanged or pWifiSsid->SSID.Cfg.isSsidChanged (HALv3)
    return TRUE;
}
```

### C) Commit/rollback implications
If the new parameter needs commit semantics, ensure the appropriate `SSID_Commit()` / rollback paths already cover the updated field or add handling.

### D) Mapping table / XML
If the DM is generated/declared via XML (often under config XMLs like `config-atom/TR181-*.XML`) you may need to add the parameter definition there as well, so it appears in the DM tree and routes into the SSID DML handlers.

Search for the SSID Private object definition in:
- `config-atom/TR181-WiFi-*.XML`
- `config-atom/TR181-WIFI-EXT-*.XML`

and add the parameter node under `Device.WiFi.SSID.{i}.Private`.

(Those XMLs were not modified in this change because the exact parameter definition is unknown.)

## Next required input

Provide the following so code can be correctly implemented:
- Full TR-181 path (leaf name)
- Data type
- Default value
- Backend source of truth (HAL field name / PSM key / OVSDB column)
- Persistence requirement
- Whether it is per-SSID instance or global
