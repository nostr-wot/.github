<div align="center">

<img src="https://nostr-wot.com/icon.svg" alt="Nostr WoT" width="80" />

# Nostr WoT

**Your identity, your keys, your trust network.**

Tools for Nostr identity and signing, passkeys, Web of Trust, and connecting your browser to your phone signer.

[Website](https://nostr-wot.com) · [Install the extension](https://chromewebstore.google.com/detail/nostr-wot-extension/gfmefgdkmjpjinecjchlangpamhclhdo) · [Documentation](https://github.com/nostr-wot/nostr-wot-extension/blob/main/docs/README.md) · [SDK](https://github.com/nostr-wot/nostr-wot-sdk)

</div>

## What we build

- **Identity and signing:** Manage Nostr accounts, approve requests from apps, and use Lightning payments through the browser extension. Connect a remote signer when you want your identity keys to stay elsewhere.
- **Passkeys:** Create and unlock accounts with compatible passkeys, with encrypted recovery options. We also develop shared SDK components and proposals for interoperability between clients. Provider support and authorized origins matter; a passkey is not automatically usable by every app. [Recovery guide](https://github.com/nostr-wot/nostr-wot-extension/blob/main/docs/passkey-recovery.md).
- **Web of Trust:** Explore your follow graph and social distance to help filter spam, discover people and inform app decisions. Social proximity is a signal, not proof that someone is trustworthy. [WoT guide](https://github.com/nostr-wot/nostr-wot-extension/blob/main/docs/wot.md).
- **Local network bridge (Experimental):** Connect the extension to Nostr WoT on your phone over Wi-Fi or Bluetooth. Supported signing and message-encryption requests go to the phone for approval, while your identity private key stays there. No cloud relay is used for this connection; the bridge page and phone bridge must remain open. Browser and device support varies. [Bridge guide](https://github.com/nostr-wot/nostr-wot-extension/blob/main/docs/local-bridge.md).

## Projects

| Project | Purpose |
| --- | --- |
| [Browser extension](https://github.com/nostr-wot/nostr-wot-extension) | NIP-07 signing, account management, site permissions, passkeys, Lightning payments and optional WoT. Available for [Chrome](https://chromewebstore.google.com/detail/nostr-wot-extension/gfmefgdkmjpjinecjchlangpamhclhdo) and [Firefox](https://addons.mozilla.org/en-US/firefox/addon/nostr-wot-extension/). |
| [JavaScript / TypeScript SDK](https://github.com/nostr-wot/nostr-wot-sdk) | Reusable libraries for identity, passkey recovery, signing, social data, private messages, payments and trust queries. |
| [WoT Oracle](https://github.com/nostr-wot/nostr-wot-oracle) | A self-hostable follow-graph indexer for social-distance and path queries. |
| [Protocol proposals](https://github.com/nostr-wot/nips/tree/proposal/passkey-held-keys) | Drafts for passkey-held Nostr keys and optional vaults. These are proposals, not adopted NIPs. |

## Build with us

Use the [SDK package guide](https://github.com/nostr-wot/nostr-wot-sdk/blob/main/docs/package-guide.md) to choose the pieces your app needs. For browser integration, start with the [extension documentation](https://github.com/nostr-wot/nostr-wot-extension/blob/main/docs/README.md).

Want your client to work with existing passkeys? Read the [passkey integration guide](https://nostrwot.com/passkey-integrations) and [request a compatibility review](https://github.com/nostr-wot/nostr-wot-extension/issues/new?template=passkey_integration.yml). Access is reviewed before origins are enabled.

## Experimental research

[Post-quantum encryption](https://github.com/nostr-wot/nostr-wot-sdk/tree/main/packages/pq) is an optional research feature, developed with [QuantaKrypto](https://quantakrypto.com). It explores hybrid encryption for compatible clients; it does not replace Nostr event signatures or protect previously encrypted messages. See the [protocol drafts](https://github.com/nostr-wot/nostr-wot-extension/tree/main/nips/pqc) and [ecosystem research](https://github.com/nostr-wot/nostr-pqc).

## Community

Built with support from [Dandelion Labs](https://dandelionlabs.io) and [MappingBitcoin](https://mappingbitcoin.com). MappingBitcoin uses WoT-based filtering in its Bitcoin merchant directory.

Contributions, interoperability work and feedback are welcome in the relevant repository. Report extension vulnerabilities through [private security reporting](https://github.com/nostr-wot/nostr-wot-extension/security/advisories/new).

Project-owned code and documentation use [GPL-3.0-only](https://www.gnu.org/licenses/gpl-3.0.html). Third-party components and earlier releases retain their own license terms.
