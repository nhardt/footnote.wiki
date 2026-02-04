## Contact Sharing Mechanisms

- Share via
  - sharesheet to Email
  - sharesheet to Nearby Share
  - sharesheet to AirDrop
  - pop up dialog to copy
- Import
  - Import via Email (hot)
  - Import via Email (cold)
  - Import via Paste
  - Import via AirDrop
  - Import via NearbyShare (hot)
  - Import via NearbyShare (cold)

## Devices

- Pixel
- Samsung
- iOS

---

Category | Test Case | Android Mechanism | iOS Mechanism | Status
-- | -- | -- | -- | --
Outbound | Share to Email | share_contact_file (FileProvider) | UIActivityViewController |  
  | Share to Quick Share | share_contact_file (Intent.SEND) | N/A |  
  | Share to AirDrop | N/A | UIActivityViewController |  
  | Copy to Clipboard | OS Copy | OS Copy |  
Inbound | Email Attachment (Cold) | handle_incoming_share | didFinishLaunchingWithOptions |  
  | Email Attachment (Warm) | onNewIntent -> JNI Channel | openURL / continueUserActivity |  
  | Quick Share (Cold) | handle_incoming_share (Stream) | N/A |  
  | Quick Share (Warm) | onNewIntent (Stream) | N/A |  
  | AirDrop (Cold) | N/A | LSSupportsOpeningDocumentsInPlace |  
  | AirDrop (Warm) | N/A | openURL |  
  | Manual Paste | UI TextArea (Direct) | UI TextArea (Direct) |  
Links | Pairing Link (Deep Link) | getDataString (footnote+pair://) | Universal Links / URL Scheme |  