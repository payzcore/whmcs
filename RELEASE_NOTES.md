# PayzCore WHMCS module v1.0.3

## Fixed
- **Amount and QR code missing on a reopened invoice:** on the second and later visits to an unpaid invoice, the payment page showed the address without the amount and without the QR code. The page now uses the amount returned by the API and the QR code saved when the payment was created. In micro-amount projects the exact amount is required for automatic matching, so this update is recommended for everyone.
- The API client reports the correct module version; one deprecation notice on current PHP versions removed.

## Updating
Copy the files over the old ones. The mapping table gets one new column (`qr_code`) automatically. The webhook callback is unchanged.

Docs: https://docs.payzcore.com/integrations/whmcs
