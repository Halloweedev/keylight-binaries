# keylight-binaries

Release artifacts for [keylight-swift](https://github.com/keylight-dev/keylight-swift). Each version is a GitHub Release with `KeylightSDK.xcframework.zip` attached. Not intended for direct use — consume the SDK via the wrapper repo.

## About Keylight

Keylight is the licensing layer for desktop apps. You keep your own Stripe account,
your own pricing, and your own customers — Keylight issues the licenses and tells your
app who is allowed to run it.

- **License keys** issued automatically when a payment completes
- **Device activations** with limits you set, and self-serve deactivation
- **Offline validation** — signed Ed25519 leases your app verifies locally
- **Feature entitlements** signed into the lease, so tiers work offline too

[keylight.dev](https://keylight.dev) · [Documentation](https://docs.keylight.dev) · [Pricing](https://keylight.dev/pricing)

### Further reading

- [How Offline License Validation Works](https://keylight.dev/blog/how-offline-license-validation-works)
- [What Is Inside a Keylight Lease: The Ed25519 Format Explained](https://keylight.dev/blog/ed25519-lease-format-explained)
