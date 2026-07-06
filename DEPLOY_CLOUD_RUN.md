# Deploy NutriScanAI to Google Cloud Run

## Quick Deployment (5-10 minutes)

### Step 1: Install Google Cloud CLI (if not installed)
Download from: https://cloud.google.com/sdk/docs/install

### Step 2: Authenticate & Set Project
```bash
# Login to Google Cloud
gcloud auth login

# Set your project (you can create a new one or use existing)
gcloud config set project YOUR_PROJECT_ID
```

### Step 3: Deploy to Cloud Run
```bash
# Deploy with environment variables
gcloud run deploy nutriscan-api \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars=GEMINI_API_KEY=YOUR_GEMINI_API_KEY
```

### Step 4: Update Android App with Your Server URL
After deployment, Cloud Run will give you a URL like:
`https://nutriscan-api-xxxxx-uc.a.run.app`

Update the config in `src/config.ts` with your deployed URL and rebuild.

## Alternative: Using Google AI Studio Integration

If you want to stay within AI Studio's ecosystem:
1. Use AI Studio's automatic deployment feature
2. Or deploy to Google Cloud Run using your AI Studio credentials

## Free Tier Limits (Generous)
- 2 million requests/month
- 180,000 vCPU-seconds
- 360,000 GiB-seconds memory
- Usually enough for small apps!

## After Deployment
1. Copy the Cloud Run URL
2. Update `src/config.ts` with the URL
3. Rebuild: `npm run build && npx cap sync android`
4. Build APK in Android Studio