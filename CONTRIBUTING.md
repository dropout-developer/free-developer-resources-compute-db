# Contributing to Free Developer Resources

Thank you for helping keep this directory accurate, up-to-date, and genuinely free for developers worldwide!

## 🎯 Inclusion Criteria

To keep this directory high quality and safe from surprise bills, all proposed resources must satisfy these rules:

1. **Genuine Permanent Free Tier**: The service must offer an **Always Free** tier that does not expire after 14 or 30 days. Trial-only services are strictly rejected.
2. **Production Usability**: The free allowance must be sufficient to run a personal project, prototype, or early MVP.
3. **Transparent Limits**: Limits (bandwidth, RAM, storage, requests) must be clearly stated in the official documentation.
4. **No Malicious / Deceptive Pricing**: Services with hidden billing triggers or deceptive signup practices are not accepted.

---

## 🛠️ How to Submit a Pull Request

### 1. Adding a New Resource
1. Fork this repository and create a branch:
   ```bash
   git checkout -b add/your-resource-name
   ```
2. Add the provider to the appropriate category section in `README.md`.
3. Add the structured object to `data/resources.json` under the `resources` array:
   ```json
   {
     "name": "Provider Name",
     "category": "Category Name",
     "url": "https://official-website.com/",
     "freeTier": "Exact verified allowance",
     "cardRequired": false,
     "bestFor": "Target use case",
     "tags": ["tag1", "tag2"]
   }
   ```
4. If applicable, add a row to the **Quick Allowance Matrix** table in `README.md`.
5. Submit a Pull Request following the PR template.

### 2. Reporting Changed Limits or Broken Tiers
If a provider has reduced, changed, or discontinued their free tier:
- Open an Issue using the **Update or Deprecated Free Tier** template.
- Or submit a PR updating the allowance details in both `README.md` and `data/resources.json`.

---

## 📋 Style Guide
- Use plain, concise, professional English.
- Always link to the official pricing or free-tier announcement page.
- Note whether a credit card is required for verification.
- Mention any dormancy/hibernation rules (e.g. Supabase pausing after 7 days).
