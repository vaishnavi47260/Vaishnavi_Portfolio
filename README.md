# Vaishnavi I — Portfolio

A static portfolio site with a hidden edit mode. No build step, no database. Everything lives in this repo.

```
index.html              page shell (do not need to touch)
css/style.css           design
css/editor.css          edit-mode design
js/app.js               renders the page from data/portfolio.json
js/editor.js            secret edit mode + publishing
data/portfolio.json     ALL your content
assets/resume/          résumé PDF(s)
assets/uploads/         images you upload from edit mode
vercel.json             tells Vercel not to cache your content file
```

## 1. Put it online (one time, about 10 minutes)

1. Create a free account at github.com.
2. Click **New repository** → name it `portfolio` → Public → **Create**.
3. Click **uploading an existing file** → drag in **everything inside this folder** (not the folder itself) → **Commit changes**.
4. Go to vercel.com → **Sign up with GitHub** → **Add New → Project** → pick `portfolio` → **Deploy**.
   No settings to change. You get a link like `portfolio-xyz.vercel.app`.
5. Optional: in Vercel → Settings → Domains, rename it to something like `vaishnavi.vercel.app`.

## 2. Edit your site

Open your live site and do any one of these:

- Type **e d i t** on your keyboard (anywhere on the page), or
- Tap the gold **VI** in the footer **5 times quickly** (works on phones), or
- Add **#edit** to the end of the address.

Edit mode opens straight away — no password.

- Every section gets an **Edit** button, or use **Sections** in the bottom bar.
- Add, delete (tap the bin twice) and reorder items with the arrows.
- Upload images to projects (first image is the cover) and a profile photo. Images are compressed automatically.
- Replace your résumé PDF from *Profile, hero and contact*.
- Press **Publish**. The site updates in about a minute.

Your work is saved as a draft on that device as you type, so closing the tab doesn't lose it.
**Backup** downloads your content as a file; **Load** brings a backup back.

## 3. The first time you press Publish on a device (one time only)

GitHub only accepts changes from an access key, so the very first Publish on each device asks for one.
After that it is remembered on that device and you are never asked again.

1. Open https://github.com/settings/personal-access-tokens/new
2. Name: `portfolio editor` · Expiration: 1 year (or longer)
3. Repository access: **Only select repositories** → `portfolio`
4. Permissions → Repository permissions → **Contents: Read and write**
5. **Generate token**, copy it, paste it into the Connect box with your GitHub username and `portfolio`.

## Good to know

- Visitors who stumble into edit mode can only change what *their own* browser shows. Nothing reaches your live site without your key, and the key exists only on your devices.
- Never paste the key into any file in this repo. GitHub scans public repos and would revoke it.
- Using a friend's or college computer? Press the disconnect button (arrow icon) in the bottom bar when done.
- Key expired or lost? Press Publish — it will ask you to connect again. To kill an old key: GitHub → Settings → Developer settings → Fine-grained tokens → delete.
- Your phone number is hidden on the page by default (`Show phone number publicly` in edit mode). It is still inside the résumé PDF.
