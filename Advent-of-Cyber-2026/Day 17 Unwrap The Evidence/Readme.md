# 🎄 Advent of Cyber 2026 — Day 17: Unwrap The Evidence

> **Category:** Digital Forensics / File Repair / Steganography  
> **Difficulty:** Beginner  
> **Tools:** `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, `unzip`  
> **Theme:** Blackout Week — repairing and examining the bandits' recovered file

---

## 📖 Overview

The GET Bandits have cut Wareville's power. McSkidy recovered a single damaged file from a machine at the power grid, but nothing will open it. Hidden inside is the intel needed to strike back.

This room teaches fundamental digital forensics: how a computer identifies files, how to repair a corrupted file by hand, how to read metadata, and how to extract data hidden inside another file.

---

## 🎯 Learning Objectives

- Understand how a computer identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file

---

## 🖥️ Setup

1. Start the **Lab Machine**.
2. Open the terminal on the Desktop.
3. The recovered file `grid_dump` is on the Desktop.

```bash
cd ~/Desktop
ls
# grid_dump
```

---

## 📦 Task 2: Bringing the Evidence Back to Life

### How a Computer Identifies a File

File extensions are just labels — anyone can rename a file. Forensic tools look at the **magic bytes** at the very start of the file.

| File Type | Magic Bytes (Hex) | Readable Marker |
|---|---|---|
| JPEG image | `FF D8 FF` | JFIF / Exif |
| PNG image | `89 50 4E 47` | PNG |
| PDF document | `25 50 44 46` | %PDF |
| ZIP archive | `50 4B 03 04` | PK |

Attackers corrupt files by damaging these first bytes. The data inside is usually still intact.

### Step 1: Identify the damaged file

```bash
file grid_dump
```

**Question:** When you first run the `file` command on the evidence (before repairing it), what does the system report the file type as?  
✅ **data**

### Step 2: Inspect the raw bytes

```bash
xxd grid_dump | head -2
```

In this case, the **entire magic signature at the start was wiped**, so you cannot match surviving magic bytes. Instead, look at the **readable marker** on the right side (like `JFIF` or `Exif`) and match it against the table.

**Question:** What type of file is the evidence?  
✅ **JPEG**

### Step 3: Repair the magic bytes

Use `hexedit` to restore the JPEG signature:

```bash
hexedit grid_dump
```

- The cursor starts on the first byte.
- Type `FF D8 FF` over the first three bytes.
- Press `Ctrl + X`, then `Y` to save.

Confirm the repair:

```bash
file grid_dump
# grid_dump: JPEG image data, JFIF standard 1.01
```

**Question:** What is the full magic byte signature (in hex) you restored to revive the evidence file?  
✅ **FF D8 FF**

### Step 4: Open the image

Once repaired, open the image and study it closely. Something in the image itself reveals the operation name.

**Question:** What did the bandits name this operation?  
✅ **OPERATION-BLACKOUT**

---

## 🔍 Task 3: What the File Remembers — Metadata

Files record hidden information about themselves called **metadata**. For photos, this is stored in **EXIF** format.

### Read all metadata

```bash
exiftool grid_dump
```

### Filter for specific fields

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

**Question:** What is the original date and time the `grid_dump` photo was taken? (Format: `YYYY:MM:DD HH:MM:SS`)  
✅ **2026:12:15 03:47:22**

### Get map-ready decimal coordinates

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

Convert to `latitude, longitude` format, adding a minus sign for West or South values. Paste into a mapping service.

**Question:** Paste the GPS coordinates into a mapping service. Which city do they point to?  
✅ **London**

---

## 🗝️ Task 4: The Bandits' Hidden Stash — Steganography

Attackers hide data inside innocent-looking files. Every file is a stream of bytes, so a readable note or an entire second file can be tucked inside a photo.

### Step 1: Find readable text

```bash
strings grid_dump
```

Look for a hidden note or a filename inside the image. In this case, you will see:

```
GETBandits note: vault key is bl4ck0ut
```

**Question:** What password did you find hidden inside the file?  
✅ **bl4ck0ut**

### Step 2: Scan for hidden files

```bash
binwalk grid_dump
```

The output will show a ZIP archive buried inside the JPEG:

```
600587  0x92A0B  Zip archive data, encrypted at least v2.0 to extract, name: orders.txt
```

**Question:** According to the `binwalk` output, what type of file is hidden inside the image?  
✅ **ZIP**

### Step 3: Extract the hidden archive

The archive is password-protected. Use the password found from `strings`:

```bash
unzip -P bl4ck0ut grid_dump
```

Then read the extracted file:

```bash
cat orders.txt
```

The recovered note contains the C2 server IP and instructions:

```
GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```

**Question:** According to the recovered note, what is the IP address of the GET Bandits' control server?  
✅ **10.10.13.37**

---

## 🧠 Key Takeaways

**Attacker view:**
- Corrupting magic bytes makes a file appear "broken" while the data remains intact.
- Metadata (EXIF) can leak timestamps and GPS locations.
- Hidden archives inside images are a common steganography technique.
- Weak passwords on hidden archives can be recovered from `strings` output.

**Defender view:**
- Never trust file extensions — always check magic bytes.
- Strip metadata from files before sharing them publicly.
- Use `binwalk` and `strings` on suspicious files to detect embedded data.
- Password-protect hidden archives, but remember the password must be stored somewhere — often nearby.
- Corrupted files are not destroyed files; forensic repair is often possible.

---

## ✅ Final Answer Summary

| Question | Answer |
|---|---|
| When you first run `file` on the evidence, what does it report? | **data** |
| What type of file is the evidence? | **JPEG** |
| What is the full magic byte signature you restored? | **FF D8 FF** |
| What did the bandits name this operation? | **OPERATION-BLACKOUT** |
| What is the original date and time the photo was taken? | **2026:12:15 03:47:22** |
| Which city do the GPS coordinates point to? | **London** |
| What password did you find hidden inside the file? | **bl4ck0ut** |
| What type of file is hidden inside the image? | **ZIP** |
| What is the IP address of the GET Bandits' control server? | **10.10.13.37** |
| According to note what must be powered off? | **grid lockout** |
