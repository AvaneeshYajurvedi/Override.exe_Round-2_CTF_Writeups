# USB Device Investigation Writeup

## Challenge

Identify the following from the registry dump:

1. Vendor name of the USB device starting with ID `0302`
2. Product name of the USB device starting with ID `0302`
3. Full ID of the USB device

Flag format:

```text
OVRD{Vendor_Name_Product_Name_Full_ID}
```

---

## Analysis

The provided registry dump contains USB storage device entries under:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR
```

We search for any device instance beginning with the ID `0302`.

Found entry:

```text
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR\
Disk&Ven_SanDisk&Prod_Cruzer_Blade&Rev_1.00\
03025212121824080407&0]
```

From this path:

- Vendor Name = `SanDisk`
- Product Name = `Cruzer Blade`
- Full ID = `03025212121824080407&0`

---

## Flag Construction

Using the required format:

```text
OVRD{Vendor_Name_Product_Name_Full_ID}
```

Final flag:

```text
OVRD{SanDisk_Cruzer_Blade_03025212121824080407&0}
```

---

## Final Answer

```text
OVRD{SanDisk_Cruzer_Blade_03025212121824080407&0}
```
