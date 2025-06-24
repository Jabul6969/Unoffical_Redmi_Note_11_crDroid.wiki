````markdown
## 📲 Installation Guide – crDroid 11.0 for Redmi Note 11 / 11 NFC (`spes`)

---

> 🛠️ Build Info:  
> **Build Type:** Unofficial  
> **crDroid Version:** 11.0  
> **Device:** Xiaomi Redmi Note 11 / 11 NFC (`spes`, `spesn`)  
> **Maintainer:** Jingexz01  
> **Build Date:** 2025-06-24  

---

## ⚠️ Disclaimer

> This is an **unofficial build** of crDroid.  
> Flash at your own risk.  
> I am **not responsible** for bricked devices, data loss, or any damage caused.

---

## ✅ Requirements

- Unlocked bootloader
- Working USB connection + ADB/Fastboot
- Compatible recovery (recommended: **crDroid Recovery**)
- Clean data wipe (format `data`)
- Basic flashing knowledge

---

## 📁 Downloads

| File                    | Link                                                                 |
|-------------------------|----------------------------------------------------------------------|
| 🔗 crDroid ROM Zip       | [Download crDroid-11.0-20250624-spes-UNOFFICIAL.zip](https://github.com/Jabul6969/Unoffical_Redmi_Note_11_crDroid/releases) |
| 🧩 Recovery (Optional)   | [crDroid Recovery – spes](https://github.com/Jabul6969/Unoffical_Redmi_Note_11_crDroid/releases) |
| 🅶 GApps (Optional)       | [NikGApps](https://nikgapps.com) / [MindTheGapps](https://mindthegapps.org) |

---

## 🧰 Flashing Instructions

---

### Step 1: Flash Recovery
Boot into **Fastboot Mode** (`Power + Volume Down`) and flash crDroid Recovery:

```bash
fastboot flash recovery crdroid-recovery-spes.img
fastboot reboot recovery
````

---

### Step 2: Wipe Data

In recovery:

```
Factory reset → Format data → Type "yes"
```

---

### Step 3: Flash ROM

* Copy the ROM `.zip` to internal storage (or use sideload)
* In crDroid Recovery:

  * `Apply update`
  * Select the `.zip` file
  * Confirm and flash

---

### Step 4: Flash GApps (Optional)

* Only if you're using a **GApps** variant
* Flash GApps `.zip` immediately **after ROM**, without reboot

---

### Step 5: Reboot

* Go back to main menu
* Select `Reboot → System`

*First boot will take a few minutes.*

---

## ℹ️ Notes

* Works on both `spes` and `spesn` — **NFC may not be functional on `spesn`**
* WFD/Miracast is not supported (blobs removed)
* FM Radio may not work on all regional variants
* Clean flash is **strongly recommended**

---

## 🙋 Support

Need help? Open an issue on github.

```

---