# Google Ads search terms review

This repository holds a free skill. After intake passes, your assistant assesses search intent and may propose negatives for eligible off-target searches. A bundled script checks proposals for literal conflicts with protected searches and supplied keywords. You decide what to add in Google Ads.

**Check every negative before you add it.** The skill can be wrong without warning you: it can approve a negative that blocks a search you want to keep, or read spend, currency or dates wrong.

The skill is in `skills/google-ads-search-terms-review/`; keep `SKILL.md`, `references/` and `scripts/` together. The skill needs no account with us and doesn't connect to your Google Ads account. The bundled scripts have no upload step. If you share an export with a hosted assistant, check its provider's data terms.
