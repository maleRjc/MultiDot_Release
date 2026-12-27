# MultiDot User Guide

> Setup, phone backup, computer import and download, and multi-disk disaster recovery — all on one page.
>
> Last updated: December 22, 2026

Download installers: [README](README.md) · Languages: [简体中文](User_Guide_zh-CN.md) · [繁體中文](User_Guide_zh-TW.md) · **English**

<a id="toc"></a>
## Contents

- [1. How it works and where your photos live](#how-it-works)
- [2. Install, sign in, and connect](#connect)
- [3. Back up phone photos and videos](#backup)
- [4. Import photos from your computer](#import)
- [5. Download computer photos to your phone](#download)
- [6. Multi-disk backup & disaster recovery (Data Backup & Mirror)](#mirror)
- [7. Free plan and Pro](#quota)
- [8. Device count and management](#devices)
- [9. Upgrade to Pro](#pro)
- [10. Account, privacy, and support](#account)
- [11. Frequently asked questions](#faq)

<a id="how-it-works"></a>
## 🏠 1. How it works and where your photos live

MultiDot is local-first: your phone backs up photos and videos to your own macOS or Windows computer over the same Wi-Fi network. Files stay on your computer's disk and do not go through MultiDot's cloud library.

Your account is used for sign-in, Pro entitlement sync, device-count management, and support. The website is for account and device management, not a photo cloud.

- Photos, videos, and backup records stay on your computer; confirm the original file location before uninstalling the desktop app.
- Your phone and computer must be connected to the same Wi-Fi network.
- Your computer must stay on with MultiDot Desktop running to connect, back up, import photos, browse the library, download computer photos, or configure multi-disk backup.

<a id="connect"></a>
## 🔗 2. Install, sign in, and connect

1. On your computer, open www.multidotalbum.com/download, download and install MultiDot Desktop, then sign up or sign in.
2. On desktop, open Settings → Storage Root Directory, choose a drive with enough space, and click Save & Apply. Phone backups cannot start until this is set.
3. Install MultiDot on your iPhone and sign in with the same account.
4. Connect your phone and computer to the same Wi-Fi, and open the connection QR code on the computer.
5. On your phone, open the Network tab and tap Scan to scan the QR code. If scanning is unavailable, enter the computer address shown on desktop manually.
6. Allow Photos, Camera, and Local Network permissions when asked. To back up your entire library on iPhone, allow access to all photos in iPhone Settings → MultiDot → Photos; if connecting fails, check that Local Network is enabled.

> 💡 Register with an email verification code; in mainland China, a +86 phone number is also supported. Sign in with your registered email/phone number and password.

<a id="backup"></a>
## ⬆️ 3. Back up phone photos and videos

1. On your phone, open Photos and select Local Photos.
2. Select the photos/videos to back up and tap Backup.
3. Wait for the upload to finish and check History. Items that were already backed up with identical content are skipped.
4. The desktop Photos page shows the new items; to add photos already on your computer, use Import Photos in the next section.

- Desktop checks available disk space and stops the backup if there is not enough room.
- Backup does not automatically delete the originals on your phone; confirm the desktop copy first, then clean up your phone if needed.
- When the free plan reaches the current account's library limit, new phone backups and computer imports are blocked; see Section 7 for how to free space.
- Common photo and video formats are supported; the exact file picker depends on the current app.
- Auto backup must be enabled on the phone, with the phone connected to the desktop and the app running; iOS controls background scheduling, so after reopening the app you may need to tap Connect to PC again. Use Backup for manually selected photos.

<a id="import"></a>
## 📥 4. Import photos from your computer

You can import photos and videos already on your computer into the current account's library so they share the same timeline as phone backups. Importing copies the files; it does not move or modify the originals.

The current desktop entry point is Import Photos, and it supports selecting multiple photos/videos at once.

1. Open the Photos page on desktop.
2. Click Import Photos at the top of the page.
3. In the file picker, select the photos/videos to import and confirm.
4. Wait for the import to finish. Files with identical content are skipped; imported items appear on the timeline.

- Common photo and video formats are supported; see the file picker for the exact formats.
- Imported items appear under Desktop Photos on your phone, where you can view and download them.
- Imports count toward the current account's free-plan library limit; when the limit is reached, imports are blocked. See Section 7 to free space.

> 💡 Keep MultiDot Desktop running while importing.

<a id="download"></a>
## 📲 5. Download computer photos to your phone

Your phone can browse the computer library and save photos/videos back to the phone album. Before downloading, keep the phone and computer on the same Wi-Fi, desktop running, and both signed in to the same MultiDot account.

1. On your phone, open Photos and switch to Desktop Photos.
2. Select the photos/videos to download.
3. Tap Download Selected and wait for the transfer to finish.
4. Open the downloaded items in your phone's photo library. Items already downloaded are marked and skipped in batch downloads.

- Download reads the computer library without deleting or moving files on the computer.
- On desktop, the Photos page shows the timeline and albums; accidentally deleted photos can be restored from Trash.
- Deleted photos first go to desktop Trash. Emptying Trash or permanently deleting items is irreversible and frees free-plan quota.
- If your phone says the phone and desktop accounts differ, switch the desktop login to the same account as the phone and try again.

<a id="mirror"></a>
## 🗄️ 6. Multi-disk backup & disaster recovery (Data Backup & Mirror)

This section in desktop Settings adds extra copies of your library: a mirror volume is good for a second drive or always-on NAS, while Offline USB is good for an external drive or USB stick. Photos stay in primary storage; the extra copies protect against disk failure, accidental deletion, and ransomware.

| Mode | Media | Sync | Main protection |
| --- | --- | --- | --- |
| Mirror Sync (Mirror) | Second internal drive / always-on NAS | New photos copied in the background; manual backfill and verification available | Protects against primary drive failure |
| Offline USB | External drive / USB stick | Manual incremental backup when connected; disconnect afterwards | Protects against ransomware, accidental deletion, power loss |

1. On desktop, open Settings and confirm Storage Root Directory has a drive selected and saved.
2. In Data Backup & Mirror Redundancy, click + Add Mirror Sync (Mirror) and choose a second drive or NAS, or click + Add Offline USB (Offline USB) and choose an external drive/USB stick.
3. Mirror: new photos are copied automatically in the background, and existing photos are backfilled when the volume is added. Use the list buttons to Backfill Mirror Now or Verify & Sync Mirror. Offline: connect the drive and click Trigger Incremental Backup, then eject safely.
4. Check Synced / Pending, Last Backup, and Online / Disconnected in the list. Click Directory Guide & Manual for details about primary, mirror, and offline storage.

- Primary, mirror, and offline storage keep independent copies. Deleting photos from the desktop library does not automatically remove copies on backup volumes; plan enough space.
- Follow the 3-2-1 rule: at least 3 copies, 2 different media types, and 1 offline copy.
- Mirror and offline volumes need enough free space and a stable connection. Eject offline drives safely and store them separately after each backup.
- To recover files, open the mirror or offline drive in your file manager. This version does not provide an in-app one-click restore.
- Multi-disk backup is local disaster recovery and is not uploaded to MultiDot's cloud. The phone only views and downloads computer photos; backup volumes are configured on desktop.

> 💡 Check the sync status in Settings regularly. Mirror and offline volumes store copies of the original files; see Directory Guide & Manual on desktop for details.

<a id="quota"></a>
## 📊 7. Free plan and Pro

The free plan counts what is in the current MultiDot account's library on this computer: up to 500 photos + 10 videos. Photos and videos are counted separately.

Moving photos to Trash does not free quota. You must empty Trash or permanently delete them on desktop.

| Item | Free | Pro |
| --- | --- | --- |
| Photos / videos in the current account's library | Up to 500 photos + 10 videos | Unlimited |
| Signed-in phones / computers | 1 phone + 1 computer | 10 phones + 3 computers |
| View / download / restore saved items | Available | Available |
| Price | Free | $1.99/month · $9.99/year · $29.99 lifetime |

- Quota is counted per MultiDot account. Each account on the same computer has its own 500/10 allowance; switching accounts does not reset the previous account's usage.
- Resetting local data clears this computer's local library and all local account data, but keeps your license; each account's quota is recalculated against the new library.
- When Pro expires, existing photos and videos stay. If the library is above the free limit, new uploads are blocked until you delete down to the limit or renew Pro.
- Temporary Pro from invitations or redemption follows Pro rules while active.

> 💡 When the current account reaches a limit, the phone shows an upgrade prompt before backup; you can also delete items on desktop and empty Trash, then continue.

<a id="devices"></a>
## 📱 8. Device count and management

Device counts are per MultiDot account: free up to 1 phone + 1 computer; Pro up to 10 phones + 3 computers. Signing in on the web does not use a phone or computer slot.

1. Open www.multidotalbum.com in a browser and sign in to your MultiDot account.
2. Go to Dashboard → Signed-in devices.
3. Check the phone and computer counts. Click Remove next to a device you no longer use and confirm.
4. Removal frees the slot; that device must verify again the next time it signs in.

- Signing in again on the same device does not consume another slot. When replacing a phone or computer, remove the old device first.
- Unbinding a phone from Desktop → Profile → Device Management also removes the matching phone from the account.
- Removing a device only frees the sign-in slot; it does not delete photos on your computer or account data.
- If a new device says the limit has been reached, remove an old device on the web or upgrade to Pro.

<a id="pro"></a>
## ⭐ 9. Upgrade to Pro

Pro removes the photo/video limits and raises the phone/computer device limits. It also unlocks the advanced features listed on the upgrade page; see the phone's Pro page for the current feature list.

Pro purchases are made in the iPhone app; once iOS 2.0 is available, they will be purchased through App Store in-app purchase. The website and desktop show the plans and sync your purchased entitlement.

- Prices: $1.99/month, $9.99/year, $29.99 lifetime.
- Open the Pro page from Settings on your phone, choose a plan, and follow the App Store payment prompt.
- Monthly and yearly plans renew automatically; manage or cancel them in iPhone Settings → Apple ID → Subscriptions. Lifetime is a one-time purchase.
- After switching phones or reinstalling, tap Restore Purchases on the Pro page to recover your entitlement (sign in with the same MultiDot account).
- Sign in with the same account on desktop and your Pro benefits will sync.
- Invite friends: after registering and signing in, open Settings to view and copy your 6-character invite code; a friend signs up, signs in, and enters it under Settings → Enter friend's invite code. Only the first 3 valid invites per code earn rewards: both sides get 30 days of Pro; the inviter earns 1 extra month per valid invite, up to 3 months total. After the third invite, binding is still recorded but neither side gets Pro, and Lifetime is not included. You cannot use your own code, and each account can bind once.
- Redemption/activation codes: enter them in the app's redemption entry; Pro time is applied automatically and can be seen in the account/entitlement record.

<a id="account"></a>
## 🛡️ 10. Account, privacy, and support

- Registration and sign-in: register with an email verification code, or sign in with your registered email/phone number and password; mainland China supports +86 phone numbers.
- Photos and videos are not uploaded to MultiDot's cloud; your local files stay under your control.
- Signing out does not delete photos on your computer; switching accounts does not clear the local library.
- Deleting your account removes cloud account data and devices, but not local photos on your computer. Manage App Store subscriptions separately in your Apple ID.
- Language: the website, desktop app, and phone app support Simplified Chinese, Traditional Chinese, and English.
- Need help: Settings → Feedback on desktop, the Help Center on the website, or email support@multidotalbum.com.

<a id="faq"></a>
## ❓ 11. Frequently asked questions

### Why does the phone say the free limit is reached?

The current MultiDot account's library on this computer has reached 500 photos or 10 videos. Delete items on desktop and empty Trash, or upgrade to Pro.

### Why has quota not returned after deleting photos?

The photos may still be in desktop Trash. Empty Trash or permanently delete them first.

### Why can't a second phone or computer sign in?

The free plan allows 1 phone + 1 computer; Pro allows more. Go to Dashboard → Signed-in devices on the web and remove an old device, or upgrade to Pro.

### Does signing in on the website use a device slot?

No. Website sign-in is for account and subscription management and does not count as a phone or computer.

### What happens to backed-up photos when Pro expires?

Photos and videos remain. If the library is above the free limit, new uploads are blocked until you delete down to the limit or renew Pro.

### What if I cannot connect to the computer?

Check that both devices are on the same Wi-Fi, MultiDot Desktop is running, and Photos, Camera, and Local Network permissions are allowed. You can also enter the computer address shown on desktop manually.

### Can I recover items after emptying Trash?

No. Emptying Trash and permanent deletion cannot be undone. Please confirm before proceeding.

### I bought Pro but desktop has not synced. What should I do?

Make sure desktop is signed in to the same MultiDot account and try Restore Purchases on the phone's Pro page. If it still differs, contact support@multidotalbum.com.

### Do imported computer photos appear on my phone?

Yes. Imported items appear on the desktop timeline; on your phone, open Photos → Desktop Photos to view and download them. Imports count toward the current account's free-plan limit.

### Does downloading computer photos to my phone delete them from the computer?

No. Download reads the computer library and saves copies to the phone album; files on the computer stay in place.

### What is the difference between Mirror and Offline USB?

Mirror connects to a second drive or always-on NAS, copies new photos automatically, and backfills existing ones. Offline USB connects to an external drive or USB stick, needs a manual incremental backup, and can be disconnected afterwards.

### Are mirror or offline files deleted automatically when I delete from the main library?

No. Mirror and offline volumes keep independent copies; deleting from the desktop library does not clean them automatically. Reserve enough space and open the drive in your file manager when you need a file.

### My phone says the desktop is not signed in or the accounts differ. What should I do?

Confirm which computer the phone is connected to in Network, and sign in on that desktop with the same MultiDot account. If the accounts differ, sign out on desktop and sign in with the phone account, then try again.

---

Download installers: [README](README.md)
