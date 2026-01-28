# Footnote Security Model: Chain of Trust

This document explains the security model and chain of trust in Footnote's peer-to-peer file sharing protocol. Each step is linked to the relevant code for auditing purposes.

## Trust Chain Overview

```mermaid
sequenceDiagram
    participant TPM as Hardware TPM
    participant PlayStore as Play Store
    participant DeviceA as Device A
    participant DeviceB as Device B
    participant Iroh as Iroh Signaling
    participant Code as Open Source Code

    Note over TPM,Code: Infrastructure Trust Layer
    TPM->>PlayStore: Device verification
    Code->>PlayStore: Signed build (manual upload)
    PlayStore->>DeviceA: Verified app install
    PlayStore->>DeviceB: Verified app install
    
    Note over DeviceA,DeviceB: Identity Establishment
    DeviceA->>DeviceA: Generate keypair
    DeviceB->>DeviceB: Generate keypair
    
    Note over DeviceA,DeviceB: Contact Exchange (User Trust Decision)
    DeviceA->>DeviceA: User decides to trust Device B
    DeviceB->>DeviceB: User decides to trust Device A
    DeviceA->>DeviceB: Share contact via NearbyShare/AirDrop
    
    Note over DeviceA,Iroh: Initial Connection Setup
    DeviceA->>Iroh: Query for Device B endpoint
    DeviceB->>Iroh: Query for Device A endpoint
    Iroh->>DeviceA: Provide Device B connection info
    
    Note over DeviceA,DeviceB: Direct P2P Connection (QUIC/TLS)
    DeviceA->>DeviceB: Establish encrypted QUIC connection
    
    Note over DeviceA,DeviceB: File Sync Protocol
    DeviceA->>DeviceB: Send signed user record
    DeviceB->>DeviceB: Verify signature & succession chain
    DeviceA->>DeviceB: Send file manifest
    DeviceB->>DeviceB: Diff against local files
    DeviceB->>DeviceA: Request specific files
    DeviceA->>DeviceA: Verify file is in allowed set
    DeviceA->>DeviceB: Send requested file contents
```

## Detailed Trust Layers

### 1. Infrastructure Layer

#### Hardware TPM
- Modern mobile devices use Trusted Platform Module for hardware-level security
- Provides attestation that the device is running unmodified software

#### App Store Distribution

- **Current state**: Manual upload from developer to store
- **Gap identified**: No automated CI/CD pipeline from GitHub → App Store yet
- **Trust requirement**: Users trust the app store's code signing verification
- **Mitigation**: Open source code allows independent verification

**Code Reference**: [Sign as part of gh build](https://github.com/nhardt/footnote/issues/30)

### 2. Identity Layer

#### Keypair Generation

Each device generates its own public/private key pair on first launch.

**Code Reference**:[vault.device_secret_key](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/model/vault.rs#L402)

**Code Reference**: [iroh::SecretKey::generate()](https://docs.rs/iroh-base/0.96.0/src/iroh_base/key.rs.html#285)

```rust
iroh::SecretKey::generate(&mut rand::rng());
```

This keypair serves as the device's cryptographic identity for all future communications.

### 3. Contact Exchange (Human Trust Decision)

The user explicitly decides who they want to establish a trust relationship with.

#### Near Field Contact Sharing

- Uses platform native sharing (NearbyShare on Android, AirDrop on iOS)
- **Trust model**: Physical proximity + environmental security
- **Attack surface**: Would require simultaneous presence + interception + file replacement
- **Risk assessment**: Extremely low for typical threat models

**Code Reference**: Contact verification in [Share/Mirror](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/service/sync_service.rs#L39)

```rust
let mut incoming_contact: Contact = serde_json::from_slice(&contact_record_bytes)?;
incoming_contact.verify()?;
vault.contact_update(nickname, &mut incoming_contact)?;
```

#### Shared Contact Risk Details

Sharing with a contact is not entirely different from sharing an email address.
Sharing your address does not grant anyone access your files, but it does give
them the device address where you can be contacted.

Contact exchange does allow a person to share files with you, not entirely different
from how they can email you a file attachment.

There are some differences to email. First, this works more like POP3 email than
SMTP. Your computer is listening for files and writing them to disk. Where they
sit on disk is inside a specific folder dedicted to that user. This part is like
email. The main difference is that if the sharing user updates a document, that
change will overwrite the previous document they sent.

[File sharing limits](https://github.com/nhardt/footnote/issues/31)

### 4. Network Connection Layer

#### Initial Signaling (Iroh Dependency)
- Devices query Iroh's signaling server to discover each other's endpoints
- **Trust requirement**: Iroh's signaling infrastructure for initial discovery
- **Scope**: Only used for NAT traversal and initial connection setup
- **Data exposure**: Connection metadata only, no file contents

#### Direct QUIC Connection
After initial discovery, devices establish a direct encrypted connection:

- Uses QUIC protocol (built on TLS 1.3)
- Authenticated using the public keys exchanged during contact sharing
- No intermediary can decrypt traffic

**Code Reference**: Connection establishment in [sync_service.rs:72]()

```rust
let conn = endpoint
    .connect(remote_endpoint_id, alpn)
    .await
    .context("Failed to connect to remote device")?;
```

### 5. File Send Protocol

The file transfer protocol implements defense-in-depth with multiple verification steps:

#### Step 1: User Record Verification
The sending device transmits a signed user record that the receiver validates.

**Code Reference**: Contact verification in [Share/Mirror](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/service/sync_service.rs#L39)

```rust
let incoming_user_record: Contact = serde_json::from_slice(&user_record_bytes)?;
incoming_user_record.verify()?;

// ...

if let Err(e) = incoming_user_record.is_valid_successor_of(&user_record) {
    tracing::error!("failed successor check: {}", e);
    anyhow::bail!("received invalid user record update");
}
```

##### Security properties of an identity record

A contact/identity record follows a chain of trust model. The first contact
record is manually verified. If you exchange via NFC (see above), signal or in
almost all "friends and family" cases, email, follow on records can be verified
to have been signed by the same key as the initial record.

If you trust the first contact record, it is verifiable that:

- Any device listening at an iroh endpoint has the corresponding private key
- The Iroh endpoints have not changed
- A successive record was signed by a user with the same private key. That
  user's self assigned nickname and all iroh endpoints are signed into the
  record.

[Contact](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/model/contact.rs)

[Contact Update](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/model/contact.rs)
```rust
    pub fn contact_update(&self, nickname: &str, new_contact: &mut Contact) -> anyhow::Result<()> {
        let contact_file_path = self.path.join(".footnote").join("contacts").join(nickname);
        let current_contact = Contact::from_file(&contact_file_path)?;
        current_contact.verify()?;
        new_contact.verify()?;

        if let Err(e) = new_contact.is_valid_successor_of(&current_contact) {
            tracing::error!("failed successor check: {}", e);
            anyhow::bail!("received invalid user record update");
        }

        new_contact.nickname = nickname.to_string();
        new_contact.to_file(contact_file_path)?;
        Ok(())
    }
```


[Valid contact update](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/model/contact.rs#L132)
```rust
    pub fn is_valid_successor_of(&self, previous: &Contact) -> Result<()> {
        //TODO: support case where successor is a leadership change
        anyhow::ensure!(
            self.id_public_key == previous.id_public_key,
            "cannot update user record, public key id mismatch"
        );
        anyhow::ensure!(
            self.updated_at > previous.updated_at
                || (self.updated_at == previous.updated_at
                    && self.signature == previous.signature
                    && !previous.signature.is_empty()),
            "Successor is not newer or is same record with matching signature"
        );
        self.verify()?;
        Ok(())
    }
```


#### Step 2: Manifest Exchange
The sender creates a manifest of files they're willing to share and sends it to the receiver.

**Code Reference**: Manifest create for share [Share](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/util/manifest.rs#L69)

**Code Reference**: Manifest transmission for [Share/Mirror](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/service/sync_service.rs#L83)


```rust
        if !note
            .frontmatter
            .share_with
            .contains(&shared_with.to_string())
        {
            continue;
        }
```

#### Step 3: Receiver-Initiated Pull
The receiver diffs the remote manifest against their local files and requests only what they need.

**Code Reference**: Diff and request in [receive_share](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/util/transfer.rs#L22)

```rust
let remote_manifest: Manifest =
    serde_json::from_slice(&manifest_bytes).context("Failed to deserialize manifest")?;
let local_manifest =
    create_manifest_full(&vault.path).context("Failed to create local manifest")?;
let files_to_sync = diff_manifests(&local_manifest, &remote_manifest);
```

#### Step 4: Sender-Side Authorization Check
Before sending each file, the sender performs a final verification that the requested file:
1. Exists in the manifest they sent
2. The requesting device has permission to read it

**Code Reference**: File authorization check for file request [can_device_read_note](https://github.com/nhardt/footnote/blob/843712e2c73f0392d6fc698e53402115ea867b46/src/util/transfer.rs#L184)

```rust
let entry = manifest
    .get(&file_uuid)
    .ok_or_else(|| anyhow::anyhow!("Requested file UUID not in manifest"))?;

let full_path = vault.path.join(&entry.path);
if !vault.can_device_read_note(&remote_endpoint_id, &full_path)? {
    continue;
}
```

This prevents a malicious receiver from requesting files outside the sender's intended sharing scope.

##### Final path check

The manifest of relative file paths comes from the sender. We do a final check to ensure the
paths live under the expected component.

**Code Reference**: [Path Checks](https://github.com/nhardt/footnote/pull/33/commits)


## Security Properties

### What You Must Trust

1. **Yourself**: You decide who to exchange contacts with
2. **Platform native sharing**: NearbyShare/AirDrop for contact exchange
3. **App Store**: For initial app distribution and updates
4. **Iroh signaling**: For initial peer discovery (metadata only)
5. **QUIC/TLS**: Standard cryptographic protocols
6. **Open source code**: Available for audit

### Attack Mitigations

| Attack Vector | Mitigation |
|---------------|------------|
| Impersonation during contact exchange | Physical proximity requirement, platform security |
| Man-in-the-middle during sync | QUIC encryption with pre-shared public keys |
| Unauthorized file access | Receiver can only request files from sender's manifest; sender validates each request |
| Malicious app updates | App store code signing, open source for independent builds |
| Compromised signaling server | Only connection metadata exposed, cannot decrypt content |

## Conclusion

Footnote's security model is based on **explicit trust relationships** between people who know each other. The architecture inverts typical app security:

- Traditional apps: Trust the platform to protect you from strangers
- Footnote: Trust your contacts; the platform just facilitates the connection

This means if you only exchange contacts with people you trust in real life, the attack surface is dramatically smaller than social platforms designed for interaction with strangers.

## Audit Checklist

For those reviewing the security model:

- [ ] Review keypair generation implementation
- [ ] Verify contact signature validation logic
- [ ] Audit manifest diff and file request logic
- [ ] Check authorization validation before file sends
- [ ] Examine QUIC connection establishment
- [ ] Review user record succession chain validation
- [ ] Test contact exchange on various platforms
- [ ] Verify no data leaks to external services

## Further Reading

- [Iroh Documentation](https://iroh.computer/docs) - P2P networking layer
- [QUIC Protocol](https://www.rfc-editor.org/rfc/rfc9000.html) - Transport security
