---
title: Reducing Your Footprint
description: Shrink the trail of personal data you leave behind, from app permissions and old accounts to data brokers, Android privacy and photo metadata.
sidebar:
  order: 6
---

Your "digital footprint" is all the data about you spread across apps, websites, companies and old accounts. You can't erase it completely, but you can make it a lot smaller and stop it growing. This page covers practical clean-up steps, from your phone to the photos you share.

## Review app permissions

Apps often ask for more access than they need. Go through them on each device.

### On your phone

On Android, look for the **Permission manager** in Settings (usually under **Security & privacy → Privacy**; the exact path varies by phone maker). On iPhone, go to **Settings → Privacy & Security**. Then check each permission type:

- **Location:** most apps only need it "while using the app", or not at all. On recent Android and iOS versions you can give **approximate** instead of precise location.
- **Camera and microphone:** only for apps that clearly need them.
- **Contacts:** giving an app your contacts shares other people's data too.
- **Files and photos:** prefer granting access to selected photos instead of the whole library, where your phone offers it.

Recent Android versions also show an indicator when the camera or microphone is in use, and can automatically remove permissions from apps you haven't used in a while. Leave that on.

### On your computer

- Review browser site permissions (Firefox: **Settings → Privacy & Security → Permissions**) for location, camera, microphone and notifications.
- Flatpak apps can have their permissions reviewed and changed with Flatseal, or with `flatpak permissions` and `flatpak override` on the command line.

## Clean up old accounts

Every forgotten account is a possible data breach waiting to happen.

1. **Find your accounts.** Your password manager is a good list. You can also search your email inbox for "welcome", "verify your email" or "confirm your account".
2. **Check for breaches.** [Have I Been Pwned](https://haveibeenpwned.com/) tells you which known data breaches included your email address. Change any reused passwords right away.
3. **Download what you want to keep.** Many services offer a data export in their account settings.
4. **Delete, don't just abandon.** Look for "delete account" or "close account" in the settings. If you can't find it, the service's help pages or privacy policy usually explain how.
5. **Remove old content.** Old posts, comments and public profiles can be found by search engines and scraped by others.

:::note
If you live in the EU or UK, the GDPR gives you the right to ask a company for a copy of your data and to have it deleted in many cases. Some other places, such as California, have similar laws.
:::

## Data brokers

**Data brokers** are companies that collect and sell personal information, such as names, addresses, phone numbers, relatives and estimated income, often gathered from public records, purchases and apps. People-search websites are one visible kind.

General steps:

- Search your full name with your city or email address to see what's out there.
- Most brokers have an **opt-out** or removal page, often linked from their privacy policy. Expect to repeat the process every so often, as data can reappear.
- Use privacy laws where they apply: request deletion under GDPR or similar laws.
- Paid removal services exist and can save time, but check what they actually do before giving them even more of your data.
- Reduce new data going in: use email aliases, avoid loyalty schemes you don't need, and give out your phone number sparingly.

## Android privacy

Stock Android on most phones sends a lot of data to Google and the phone maker. Some options, roughly from easiest to most involved:

- **Tighten the settings you have:** review your Google account's activity controls, turn off ad personalisation, and remove apps you don't use.
- **Use F-Droid:** [F-Droid](https://f-droid.org/) is an app store containing only free and open-source apps. It labels apps with "anti-features", such as tracking or dependence on non-free services, so you know what you're installing.
- **Install a privacy-focused Android system:**
  - [GrapheneOS](https://grapheneos.org/) is a security- and privacy-hardened Android that runs only on Google Pixel phones. It can run Google Play services in a sandbox, with no special access, if you need apps that depend on them.
  - [LineageOS](https://lineageos.org/) is a free Android distribution that supports many devices and can extend the life of phones that no longer get updates. It's less focused on security hardening than GrapheneOS.

:::caution
Installing a new operating system on a phone means unlocking the bootloader, which **wipes all data on the phone**. Back everything up first and follow the project's official instructions for your exact model.
:::

## Photo metadata

Photos from phones and cameras often contain **EXIF metadata**: the date and time, the camera or phone model, and often the **exact GPS location** where the photo was taken. Sharing a photo taken at home can reveal your address.

Many social networks strip this metadata from public uploads, but you can't rely on every site or chat app doing so. Files sent by email or uploaded to file-sharing sites usually keep it.

### exiftool

`exiftool` reads and edits metadata in images and many other files. Install it with the package `libimage-exiftool-perl` (Debian/Ubuntu), `perl-Image-ExifTool` (Fedora) or `perl-image-exiftool` (Arch).

View metadata:

```bash
exiftool photo.jpg
```

Remove all metadata:

```bash
exiftool -all= photo.jpg
```

exiftool keeps a copy of the original as `photo.jpg_original`. Delete that copy once you've checked the result.

### mat2

`mat2` (Metadata Anonymisation Toolkit) removes metadata from images, PDFs, office documents and audio files. It's packaged as `mat2` on major distros.

```bash
mat2 --show photo.jpg   # list metadata
mat2 photo.jpg          # create a cleaned copy
```

The cleaned copy is saved as `photo.cleaned.jpg`, leaving the original untouched.

:::tip
Documents carry metadata too: PDFs and office files often include the author's name, software versions and edit history. Run them through mat2 before sharing them publicly.
:::

You can also turn off location tagging in your phone's camera app, so new photos don't record GPS data in the first place.

## See also

- [Email Privacy](/privacy/email-privacy/): aliases to keep your address off broker lists.
- [Browser Privacy](/privacy/browser-privacy/)
- [Threat Modeling](/security/threat-modeling/)
