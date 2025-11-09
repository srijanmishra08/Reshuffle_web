# Reshuffle Web Landing Page

This is the landing page for Reshuffle business card sharing via QR codes. When users without the Reshuffle app scan a QR code (using iOS camera), they are directed to this page which:

1. **Attempts to open the Reshuffle app** (if installed)
2. **Shows an App Store download button** (if app is not installed)

## Features

- Beautiful gradient design matching the Reshuffle brand
- Automatic app detection and opening
- Clear call-to-action for App Store download
- Responsive design for all devices
- Feature highlights for new users

## Deployment Instructions

### Option 1: GitHub Pages (Recommended - Free)

1. Create a new GitHub repository named `reshuffle-web` or similar
2. Upload the `index.html` file to the repository
3. Go to repository Settings → Pages
4. Set source to "main" branch, root folder
5. Your page will be available at: `https://yourusername.github.io/reshuffle-web/`

**Important:** You'll need to configure Universal Links to point to this domain.

### Option 2: Netlify (Easy Deployment)

1. Create a free Netlify account
2. Drag and drop the `web-landing` folder to Netlify
3. Get your custom domain or use the provided `.netlify.app` domain
4. Configure your custom domain `reshuffle.app` to point to Netlify

### Option 3: Custom Domain

1. Purchase the domain `reshuffle.app` (if not already owned)
2. Host the `index.html` file on any web server
3. Ensure HTTPS is enabled (required for Universal Links)
4. Configure DNS to point to your hosting

## Universal Link Configuration

For Universal Links to work properly, you need to:

1. **Create `.well-known/apple-app-site-association` file** on your domain root:

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "TEAMID.com.srijan.Reshuffle",
        "paths": ["/card/*"]
      }
    ]
  }
}
```

2. **Host this file at:** `https://reshuffle.app/.well-known/apple-app-site-association`
   - Must be served over HTTPS
   - Content-Type: `application/json`
   - No file extension
   - Must be accessible without authentication

3. **Update Info.plist** in the Xcode project (already done):
   - Associated Domains capability enabled
   - Domain: `applinks:reshuffle.app`

4. **Update App Store ID** in `index.html`:
   - Current: `id6740192529`
   - Verify this matches your actual App Store listing

## Testing

### Test with App Installed:
1. Generate a QR code with format: `https://reshuffle.app/card/{userId}`
2. Scan with iOS camera
3. Should open Reshuffle app and save the card

### Test without App Installed:
1. Generate same QR code
2. Scan with iOS camera on device without app
3. Should show landing page with App Store button

### Direct URL Testing:
- Visit: `https://reshuffle.app/card/testUserId123`
- Should redirect appropriately based on app installation

## URL Format

The QR codes now generate Universal Links in this format:
```
https://reshuffle.app/card/{userId}
```

Where `{userId}` is the Firebase UID of the card owner.

## Maintenance

- Keep the App Store ID updated if it changes
- Update branding/colors to match app updates
- Monitor analytics to track QR code scans
- Consider adding user testimonials or screenshots

## Files Modified in Xcode Project

1. `BarcodeView.swift` - Updated QR code generation to use Universal Links
2. `ReshuffleWidget.swift` - Updated widget QR code to use Universal Links
3. `SceneDelegate.swift` - Added Universal Link handling
4. `MyCards.swift` - Updated QR scanner to recognize Universal Links
5. `Info.plist` - Associated Domains configured (verify in Xcode)

## Support

If users have issues:
- Ensure iOS 13+ (required for Universal Links)
- Check that device has camera permissions
- Verify network connectivity
- Clear Safari cache if having issues with Universal Links
