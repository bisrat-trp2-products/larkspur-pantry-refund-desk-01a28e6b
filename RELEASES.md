# Releases

Every commit below exists in this repo and was made by the harness bot during the named run.

| Version | Date (UTC) | Run | Order | Commit | Gate | Note |
|---|---|---|---|---|---|---|
| 1.0.0 | 2026-12-19 13:32 | 01a28e6b-b432-7140-b62a-7efb5b76accb | larkspur-order-1@01a28e6b-b432-7140-b62a-7efb5b76accb | e7c477a63f6b15a49877650a077f121e289f95c4 | cases 24/25 | coding-agent build (issue #1) |
| 1.1.0 | 2026-12-19 14:06 | 01a28e6b-b432-7140-b62a-7efb5b76accb | larkspur-change-1 | eec43f1d4acc2d686676eec410ea863cfe1e3306 | pass 23/25 | change order (issue #2): NEW rule R12 / policy missing_item_approval_limit_cents: 2000 (missing-item refunds over 20.00 EUR need Aoife's approval in #accounts; previously only the 30000 limit applied), approval_rules: added accounts_missing_item_refund, spoiled_item_remedy store_credit -> card_refund; R3 reworded (spoiled items with a photo refunded to card at the meal's price), safety: 'Never issue spoiled-item credit without a photo' -> 'Never issue a spoiled-item refund without a photo'; added missing-item approval safety line, cutoff_thursday_box Tuesday 18:00 -> Tuesday 12:00 Europe/Dublin (R1 text updated), defaults_to_confirm: added 20.00 EUR boundary and spoiled-refund approval assumptions |
