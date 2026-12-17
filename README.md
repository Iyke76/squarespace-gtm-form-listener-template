# Squarespace Form Listener: GTM template

A Google Tag Manager tag template for the Squarespace native Form Block. It pushes three dataLayer events:

| Event | When it fires |
| --- | --- |
| `squarespace_form_success` | Once, after Squarespace has saved the entry (the `/api/form/SaveFormSubmission` response), or on a same-domain thank-you page |
| `squarespace_form_failed` | After a submit Squarespace rejected. Field titles only, never what was typed |
| `squarespace_form_abandon` | A started form left without submitting (tab closed, tab hidden, page change). Never what was typed |

The success event can carry normalised email, phone, name and address for Google Ads Enhanced Conversions and Meta CAPI, plus an `ec_event_id` for deduplication.

## Install

1. In GTM, go to **Templates**, **Tag Templates**, **Search Gallery**, and add **Squarespace Form Listener**. Before the gallery listing is live: **New**, menu, **Import**, choose `template.tpl`, **Save**.
2. Create a tag from it and fire it on **Initialization - All Pages**.
3. Pick a contact data mode, then add Custom Event triggers for the three events and attach your GA4, Google Ads or Meta tags.

Full walkthrough: [iyrexmedia.com/squarespace-gtm-tracking](https://iyrexmedia.com/squarespace-gtm-tracking/)

## Fields

| Field | Default | What it does |
| --- | --- | --- |
| Contact data in the dataLayer | Plain | Plain (for Enhanced Conversions), Hashed (email and phone only as SHA-256) or None |
| Count a lead only on a confirmed save | On | Off also counts a page unload right after Submit |
| Track form abandonment | On | Pushes `squarespace_form_abandon` |
| Treat the tab going hidden as an exit | On | Catches mobile app switches |
| Payload, Failed events, Raw field values | Lean, Minimal, Off | Advanced. Full restores the v3.3.0 key set |
| Form name field, phone country code, extra fields to strip, debug | | Advanced |
| Listener file | Pinned release on jsDelivr | Change only the commit or tag after `@` |

## Permissions

- **Accesses global variables:** reads and writes `window.EC_FORM_CONFIG`, the listener's settings.
- **Injects scripts:** only `https://cdn.jsdelivr.net/gh/Iyke76/squarespace-gtm-form-tracker@*`, the listener's own releases.
- **Logs to console:** only in debug and preview.

GTM's template sandbox can't listen to form fields or network responses, so the template sets the config and loads the listener file. The listener's code, tests and changelog are in [Iyke76/squarespace-gtm-form-tracker](https://github.com/Iyke76/squarespace-gtm-form-tracker) (MIT). The template is tested there too, against a stand-in for GTM's test API and the real listener.

## Limits

- Native Form Block only, including forms opened in a lightbox. Newsletter blocks, promotional pop-ups and third-party embeds are not covered.
- Squarespace doesn't document its form endpoints, so test after major Squarespace updates.
- A redirect to another domain can't be recalled on the thank-you page.

## License

The template is licensed under Apache 2.0 (see `LICENSE`). The listener it loads is MIT.

## Author

Iyke Abel, Iyrex Media. [LinkedIn](https://www.linkedin.com/in/iykeabel/) · [iyrexmedia.com](https://iyrexmedia.com/)
