# Deploy NutriScanAI to Vercel

## One-Click Deployment

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repository
3. Add Environment Variable:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** `AIzaSyAeeuBM6gFea5A8lO3t6-MvLJEWnsOvJnA`
4. Click **Deploy**

## Your App Will Be Live At:
`https://nutriscan-ai-[random].vercel.app`

## Next Steps for Android APK

After deploying to Vercel:

1. Copy your Vercel URL (e.g., `https://nutriscan-ai-xyz.vercel.app`)

2. Update `src/config.ts` with your Vercel URL:
   ```typescript
   export const API_BASE_URL = "https://nutriscan-ai-xyz.vercel.app";
   ```

3. Rebuild the Android assets:
   ```bash
   npm run build
   # Then copy to Android:
   # Windows: Copy-Item -Path "dist\*" -Destination "android\app\src\main\assets\public" -Recurse -Force
   ```

4. In Android Studio:
   - **Build > Make Project** or **Run > Run 'app'**
   - Generate APK for your friend

## How It Works

- **Frontend:** Static files served from `dist/` folder
- **Backend:** Your Express server runs as a Vercel Node.js function
- **CORS:** Enabled to allow mobile WebView requests
- **Same-origin:** Both frontend and backend use the same Vercel URL