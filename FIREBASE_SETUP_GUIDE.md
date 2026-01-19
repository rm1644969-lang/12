# Firebase Setup Guide for PinkDrop

## Problem You're Facing
- Admin can add products, but they don't appear on the main page when hosted on GitHub Pages
- This is because the database needs proper Firebase Realtime Database configuration

## Solution Steps

### 1. Configure Firebase Realtime Database Rules

Go to [Firebase Console](https://console.firebase.google.com/):

1. Select your project: **drop-shoping-342f5**
2. Go to **Realtime Database** (not Firestore)
3. Go to the **Rules** tab
4. Replace the rules with this (PUBLIC for demo, restrict in production):

```json
{
  "rules": {
    "products": {
      ".read": true,
      ".write": true
    },
    "orders": {
      ".read": true,
      ".write": true
    }
  }
}
```

5. Click **Publish**

### 2. Enable Real-time Sync

The code now includes real-time listening. When you:
- **Add a product in admin** → It saves to Firebase
- **Main page automatically updates** → Products appear instantly

### 3. Test the Flow

1. Go to: `https://yourusername.github.io/admin.html`
2. Login with password: `admin123`
3. Add a product
4. Click "Save Product"
5. Go back to: `https://yourusername.github.io/`
6. Products should now appear automatically (if Firebase is properly configured)

### 4. If Still Not Working

**Check Browser Console (F12 → Console tab)**:

```javascript
// Paste this to test Firebase connection:
firebase.database().ref('products').once('value').then(snap => {
  console.log('Firebase data:', snap.val());
}).catch(e => console.error('Error:', e));
```

**You should see your products logged.**

### 5. Alternative: Manual Sync Button

If Firebase doesn't sync automatically, use the **Sync Firebase** button on admin page:
- Button appears next to "Add / Edit Product" heading
- Refreshes products from Firebase to main page

## What Changed in Your Code

1. **app.js** - Added real-time Firebase listener in page load
2. **app.js** - Added `syncFromFirebase()` function for manual sync
3. **admin.html** - Added "Sync Firebase" button

## How It Works

- When you save a product, it goes to **Firebase Database** + **localStorage**
- Main page listens to Firebase for real-time updates
- If offline, localStorage is used as fallback

## For Production

Once working, tighten Firebase rules:

```json
{
  "rules": {
    ".auth": "auth.token.email.endsWith('@yourdomain.com')",
    "products": {
      ".read": true,
      ".write": "root.child('auth').val() == true"
    },
    "orders": {
      ".read": "root.child('auth').val() == true",
      ".write": "root.child('auth').val() == true"
    }
  }
}
```

---

**Need help?** Check Firebase Console → Database → check if `products` node exists with data.
