# CrowdPlay iOS SDK

This repository owns the native Swift wrapper and SPM-based `Example` host. CrowdPlay's
Flutter SDK export scripts populate the generated package and `SwiftPackages`
directory for release. Native source changes alone do not regenerate those artifacts.

## Installation

Add a generated SDK release through its Git URL in Xcode and select the
`crowdplaysdk` product. A complete local checkout can also be added as a package.
Use iOS 16 or later and Xcode 26.2 or later with the Firebase 13 exports. Resolve
the host's Firebase dependencies and the SDK's dependencies as one compatible graph.

Preserve the host's URL scheme and forward supported app links to
`CrowdplaySdk.shared.handleAppLink(appLink:vc:)` as demonstrated by the example app.

Hosts consuming the precompiled Dart artifacts do not need Flutter installed.
Xcode compiles the native source packages and resources.

Custom containers that manage their own UIKit appearance transitions should
forward them to the CrowdPlay child view controller.

## Example

Before building the example, place the Firebase configuration for your iOS app
at `Example/crowdplaysdk/GoogleService-Info.plist`. Keep this file local.

Once the complete SDK export is available, open `Example/crowdplaysdk.xcodeproj`
and use the bundle identifier registered for that app in Firebase.
The example consumes the root package.

The example retains its SSO, logout, points and loyalty QR-code demonstrations.
Its original callback scheme, `cpsdkdemopod`, and notification-permission behavior
are preserved.

To run the example on a device, select your development team and configure
signing for the example target in Xcode.

## Author

Matthew Baker, matt@bakermatt.com

## License

crowdplaysdk is available under the MIT license. See [LICENSE.md](LICENSE.md).
