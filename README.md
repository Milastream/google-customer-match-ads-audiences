[Google Customer Match Ads Audiences](https://apify.com/alizarin_refrigerator-owner/google-customer-match-ads-audiences?fpr=data)

# Google Customer Match - Google Ads Audiences

Create and manage Google Ads Customer Match audiences. Upload customer lists with auto-hashing, create similar audiences, manage offline conversions. Direct integration with Google Ads API.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Google Ads API developer token

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "list_customer_lists",
  "developerToken": "YOUR_API_KEY_HERE",
  "clientId": "YOUR_API_KEY_HERE",
  "clientSecret": "YOUR_API_KEY_HERE",
  "refreshToken": "YOUR_API_KEY_HERE",
  "membershipLifeSpan": 365,
  "uploadKeyType": "CONTACT_INFO",
  "isAlreadyHashed": false
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"list_customer_lists"` | Yes* | The operation to perform |
| `developerToken` | string | - | Yes* | Google Ads API developer token |
| `clientId` | string | - | Yes* | Google OAuth 2.0 client ID |
| `clientSecret` | string | - | Yes* | Google OAuth 2.0 client secret |
| `refreshToken` | string | - | Yes* | Google OAuth 2.0 refresh token |
| `customerId` | string | - | No | Google Ads customer ID (format: 123-456-7890 or 1234567890) |
| `loginCustomerId` | string | - | No | Manager account ID if accessing via MCC |
| `userListId` | string | - | No | ID of the customer list to operate on |
| `listName` | string | - | No | Name for the customer list |
| `listDescription` | string | - | No | Description for the customer list |
| `membershipLifeSpan` | integer | `365` | No | Number of days a user remains in the list (30-540, or 10000 for unlimited) |
| `users` | string | - | No | JSON array of user objects with email, phone, firstName, lastName, countryCode, postalCode fields |
| `uploadKeyType` | string | `"CONTACT_INFO"` | No | Type of user identifier being uploaded |
| `isAlreadyHashed` | boolean | `false` | No | Set to true if user data is already SHA256 hashed |
| `consent` | string | - | No | JSON object with ad_user_data and ad_personalization consent status (GRANTED/DENIED) |
| `sourceUserListId` | string | - | No | Source list for creating similar audience |
| `conversions` | string | - | No | JSON array of conversion objects with gclid, conversionAction, conversionDateTime, conversionValue |
| `webhookUrl` | string | - | No | URL to receive results via webhook |
| `demoMode` | boolean | `true` | No | Run with sample data for testing (no external API calls) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Audience Uploaded | Each customer match audience uploaded | $0.02 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**