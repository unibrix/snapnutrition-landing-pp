<!-- AUTO-GENERATED from gemini-calorie-tracker.html. Do not edit by hand; edit the HTML and run python scripts/html_to_md.py. -->

> **Markdown version** of [https://snapnutritionai.app/gemini-calorie-tracker.html](https://snapnutritionai.app/gemini-calorie-tracker.html) — a clean, agent-friendly mirror of the HTML page.

# Gemini Calorie Tracker for iPhone: Set Up Your Own API Key

Create a Gemini API key in Google AI Studio, add it to SnapNutrition AI, and log meals by photo. What it costs, what Google does with the photos, and where the limits are.

Last updated: December 1, 2026

**Short answer:** SnapNutrition AI, the iPhone app made by Unibrix, can run its food analysis on your own Google Gemini API key. You create the key in Google AI Studio, paste it into the app under Settings, and every scan goes from your iPhone straight to Google. Google's pricing page lists a Free Tier for the model the app uses, Gemini 3.5 Flash-Lite, with input and output "Free of charge" (checked December 1, 2026). Google sets the limits and can change them.

## What you need

- An iPhone or iPad with [SnapNutrition AI](https://apps.apple.com/app/apple-store/id6757797704?pt=127600824&ct=website&mt=8) installed.
- A Google account. Google's terms say: "You must be 18 years of age or older to use the APIs."
- About five minutes. Google's billing page says "New accounts begin on the Free Tier"; a payment method is part of upgrading to the Paid Tier.

## Step 1: Create a Gemini API key in Google AI Studio

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with your Google account.
2. Accept the terms. For new users, Google says AI Studio "automatically creates a default Google Cloud project and API key after you accept the Terms of Service."
3. If no key is listed, click **Create API key**. If you already have a Google Cloud account, AI Studio does not create a default project: import one of yours first with **Import projects**.
4. Copy the key. Treat it like a password: anyone who has it can use your quota.

## Step 2: Add the key to SnapNutrition AI

1. In the app, open **Settings**, then **AI Configuration**.
2. Under AI Service Mode, choose **Own Key**, then tap **Set Up API Key**.
3. Set **Provider** to Google Gemini.
4. Paste the key into the **API Key** field and tap **Continue**. The app checks the key with Google before saving it, then stores it in the iOS Keychain on your device.

The same choice is offered when you first open the app, so a new install can go straight to the key.

## Step 3: Log a meal

Take a photo of your plate, pick one from your library, or describe the meal by voice or text. The estimate comes back as calories, protein, carbs, and fat, and you can edit portions and ingredients before saving. Barcode scanning and manual entry work without any AI request.

## What does a Gemini key cost?

On December 1, 2026, Google's [Gemini API pricing page](https://ai.google.dev/gemini-api/docs/pricing) listed two tiers for Gemini 3.5 Flash-Lite. On the Free Tier, input and output are both "Free of charge". On the Paid Tier they are billed per million tokens ($0.30 for input, $2.50 for output).

The Free Tier has rate limits, and Google no longer prints fixed numbers for them: "Rate limits depend on a variety of factors (such as your usage tier) and can be viewed in Google AI Studio." Open Google AI Studio to see yours. Requests-per-day quotas "reset at midnight Pacific time."

SnapNutrition AI does not charge for scans made with your own key. Its one paid option, Auto Mode, is $2.99 a month or $29.99 a year after a 3-day free trial, for people who would rather not manage a key.

## What Google does with your food photos

- The photo or meal description travels from your iPhone to Google. SnapNutrition AI operates no server in this path and never receives it.
- On the Free Tier, Google's pricing page says "Content used to improve our products," and its terms add that "human reviewers may read, annotate, and process your API input and output."
- On the Paid Tier, Google's pricing page says content is not used to improve its products.
- In the European Economic Area, Switzerland, and the United Kingdom, Google's terms apply the Paid Services data terms to all services, "including Google AI Studio and unpaid quota in the Gemini API."

If human review matters to you, keep people and documents out of the frame, use the Paid Tier, or pick a different provider. Our [privacy-first guide](https://snapnutritionai.app/privacy-first-ai-calorie-tracker.html.md) follows the whole path of a food photo.

## Limits worth knowing

- **The agreement is between you and Google.** Google writes its API terms for developers: use is "for developers building with Google AI models for professional or business purposes, not for consumer use." The key and the account are yours, so read the [Gemini API terms](https://ai.google.dev/gemini-api/terms) before you rely on it.
- **The Free Tier can change.** It is Google's commercial decision. Its terms say pricing changes take effect "30 days after they are posted."
- **Unused keys can stop working.** Google says: "Starting May 7, 2026, the Gemini API blocks unrestricted API keys that have been dormant for an extended period." If an old key is rejected, create a new one.
- **A photo estimate is an estimate.** See [how accurate AI calorie counters are](https://snapnutritionai.app/ai-calorie-counter-accuracy.html.md) and how to correct a result.

## If the key does not work

- **The app says the key is invalid.** Copy the whole key again from AI Studio. If it was created long ago, create a new one there.
- **The app says the key belongs to another provider.** Check that Provider is set to Google Gemini.
- **Scans stop partway through the day.** You have probably reached a rate limit. Check your limits in AI Studio; daily quotas reset at midnight Pacific time.

## Other providers

Gemini is one of four providers the app accepts, with OpenAI, Anthropic, and OpenRouter. Each key is kept in its own Keychain slot, so you can switch without losing the others. The [BYOK guide](https://snapnutritionai.app/byok-calorie-tracker.html.md) covers costs and tradeoffs across all four.

## Frequently Asked Questions

### Can I use Google Gemini as a calorie tracker?

Yes, with an app around it. Gemini reads the food photo and returns an estimate; SnapNutrition AI supplies the camera, the diary, goals, widgets, and the Apple Watch app. With your own Gemini API key in the app, each scan goes from your iPhone to Google and comes back as calories, protein, carbs, and fat. Google writes its API terms for developers, so read them before you rely on the key.

### Is a Gemini API key free?

Google's pricing page lists a Free Tier for Gemini 3.5 Flash-Lite, the model SnapNutrition AI requests, with input and output marked free of charge (checked December 1, 2026). Google sets the rate limits, shows them in Google AI Studio, and can change the tier.

### Do I need a credit card or a Google Cloud account?

Google's billing page says new accounts begin on the Free Tier, and a payment method is part of upgrading to the Paid Tier. New users do not set up Google Cloud themselves: Google AI Studio creates a default Google Cloud project and an API key when you accept its terms. You need a Google account and must be 18 or older.

### Does Google see my food photos?

Yes. The photo or meal description is sent to Google for analysis, and SnapNutrition AI never receives it. On the Free Tier, Google's pricing page says content is used to improve its products, and its terms say human reviewers may read it. In the European Economic Area, Switzerland, and the United Kingdom, Google applies its Paid Services data terms to the unpaid quota as well.

### Which Gemini model does SnapNutrition AI use?

Gemini 3.5 Flash-Lite (model ID gemini-3.5-flash-lite), as of app version 2.0. It is the model whose Free Tier row is quoted in this guide.

### What happens when I reach Gemini's free limit?

AI scans fail until the quota resets; Google says requests-per-day quotas reset at midnight Pacific time. Barcode scanning and manual entry keep working because they do not use AI. You can also switch to another provider's key or to optional Auto Mode.

## Sources

- [Google: using Gemini API keys](https://ai.google.dev/gemini-api/docs/api-key)
- [Google: Gemini API pricing, Free Tier and Paid Tier](https://ai.google.dev/gemini-api/docs/pricing)
- [Google: Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- [Google: Gemini API billing](https://ai.google.dev/gemini-api/docs/billing)
- [Google: Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms)
- [SnapNutrition AI data-flow and retention details](https://snapnutritionai.app/privacy.html.md)

Have a Gemini key ready? Download SnapNutrition AI and add it in Settings.

[![Download SnapNutrition AI on the App Store](https://snapnutritionai.app/images/download-on-the-app-store.svg?v=2)](https://apps.apple.com/app/apple-store/id6757797704?pt=127600824&ct=website&mt=8)

## Related reading

- [What BYOK means in a calorie tracker](https://snapnutritionai.app/byok-calorie-tracker.html.md)
- [What makes an AI calorie tracker privacy-first?](https://snapnutritionai.app/privacy-first-ai-calorie-tracker.html.md)
- [How accurate are AI calorie counters?](https://snapnutritionai.app/ai-calorie-counter-accuracy.html.md)
- [Best free AI calorie tracker apps in 2026](https://snapnutritionai.app/best-free-ai-calorie-tracker-apps-2026.html.md)
- [SnapNutrition AI homepage](https://snapnutritionai.app/)

Google's terms, prices, and limits are Google's and can change; this guide records what its pages said on December 1, 2026. SnapNutrition AI is made by Unibrix and is not affiliated with Google. It is for general food logging and wellness support, not medical advice.
