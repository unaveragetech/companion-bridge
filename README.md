# companion-bridge

Transport for the Muse Companion **Jesse Bridge** (v2.6+).

`command.json` holds one signed, encrypted command at a time. The phone
polls it, verifies the HMAC signature with its pairing secret, decrypts,
executes on-device, and posts the encrypted result as a comment on the
bridge-results issue. Payloads are AES-256-CTR encrypted with a key
derived from the pairing secret; nothing readable is stored here.
