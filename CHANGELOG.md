# Change Log
Breaking changes and additions to to Onfleet SDK will be documented in this file.

## [Unreleased]

### Added Features

- **Dispatcher override for the task completion geofence**

### Added

- `Onfleet.Task.allowCompletionOutsideGeofence` (`Bool`) indicates whether a dispatcher has allowed completion outside the task’s geofence. It defaults to `false` when a full task record omits the field.
- `Onfleet.Organization.bulkPickupPackageCompletionReasons` (`[Onfleet.PackageCompletionReason]`) lists the organization’s package completion reasons for bulk pickup tasks.

## [0.48] - 2026-08-11

### Breaking Changes

- `Onfleet.Task.CompletionRequirement.photos` changed type from `CompletionRequirement` to the new `CompletionRequirementByOutcome`, which carries a separate requirement per completion outcome. Any call site reading the photo requirement directly must go through the outcome it means — `requirements.photos.onSuccess` for the existing behaviour, `requirements.photos.onFailure` for the new failure path. Reading `requirements.photos` as a `CompletionRequirement` no longer compiles.
- `CompleteTaskError.ValidationFailure` gained a `.failurePhotoNotProvided` case, raised when a task is completed as a failure while a photo is required for that outcome. Because that enum is `@frozen`, an exhaustive `switch` over it will no longer compile — add a branch for `.failurePhotoNotProvided`.

### Added Features

- **Go-on-duty geofence**
- **Photo requirement on failed task completion**

### Added

- Go-on-duty geofence configuration on `Onfleet.Organization.ApplicationConfiguration.OnDutyGeofence`, exposed as `onDutyGeofence`, with a `.default` configuration. It is a distinct configuration from the existing task-completion `Geofence` and carries its own radius, so the two are configured independently.
- `Onfleet.Task.CompletionRequirementByOutcome`, pairing an `onSuccess` and an `onFailure` `CompletionRequirement`, so a requirement can differ between a successful and a failed completion.

### Changed

- `DriverContext.InitializationError` and `KeychainDataStoreAtomicAddError` now conform to `Foundation.LocalizedError` and provide `errorDescription`, so `error.localizedDescription` returns an explanation rather than a generic Foundation-synthesised string. Both were previously plain `Swift.Error`. This is an additive conformance; no existing declaration changed.
- The shipped xcframework no longer bundles debug symbols. Its `Info.plist` no longer carries a `DebugSymbolsPath` key, which previously named a `dSYMs` directory that was never actually published. The published artifact drops from roughly 444 MB to 96 MB. No integrator-facing behaviour changes: CocoaPods never read that key, and symbolication of SDK frames was never available through this channel.

## [0.47] - 2026-07-16

### Breaking Changes

- **Local storage moved from Core Data to Realm, and existing on-device data is NOT migrated — it is deleted.** On the first launch after upgrading from 0.43, each per-module store opens as a new, empty Realm and the legacy Core Data `.sqlite*` files in the same directory are removed once the first UI has been presented. Nothing is read from them first; there is no migration path.

  Most of what is lost is a server-backed cache and is restored by one sync. **Two stores are not**, and their contents never reached the Onfleet backend:

  - **Queued offline task operations.** Task starts and completions a driver performed while offline are held only in this store. Each queued completion carries the full proof-of-delivery record captured at the door — signature, photo references, scanned barcodes, age verification, PIN verification, completion reason and notes, geofence attempts and location. These are discarded, the task re-materializes from the server in its pre-action state, and the driver must redo the work. The loss is silent: an empty queue is indistinguishable from a drained one.
  - **Pending photo and signature uploads.** The upload index is wiped while the image files themselves remain on disk, orphaned — so the uploads never complete and the bytes are never reclaimed. A proof-of-delivery photo cannot be recaptured after the driver has left the drop-off.

  Also unrecoverable but low impact: up to 8192 un-uploaded GPS points, and active-task statistics feeding one completion payload.

  **Before shipping an app built against 0.47, drain the queue on 0.43:** get drivers online and fully synced, and confirm no pending uploads remain, before they take the update. Consider gating the upgrade on a synced state.

- `DriverContext.initSDK(with:environment:app:loggers:)` now `throws`. Add `try` at the call site and handle the new `DriverContext.InitializationError` — `.alreadyInitialized` (the SDK was already initialized) and `.protectedDataUnavailable` (the device is locked and protected storage cannot be opened, so initialization must be retried once the device is unlocked).
- The organization and worker image URL builders were replaced by `Onfleet.ResourceURL`-returning accessors. Removed: `makeSmall(_:)`, `makeMedium(_:)`, `makeExtraSmall(_:)`, their `from: Onfleet.Organization` / `from: Onfleet.OrganizationInfo` overloads, and `getImageUrlSmall()` / `getImageUrlMedium()` / `getImageUrlExtraSmall()`. Use `makeWorkerImage(_:)`, `makeOrganizationImage(_:)`, `makeResourceURL(from:)`, and `getImageResourceURL()` instead — each returns an optional `Onfleet.ResourceURL` rather than a size-specific `URL`, and the size is selected when the resource is resolved.
- `CompleteTaskError.ValidationFailure` gained a `.pinNotVerified` case. Because that enum is `@frozen`, an exhaustive `switch` over it will no longer compile — add a branch for `.pinNotVerified`.
- `Legacy.DriverProfileDetails`, its nested `Vehicle`, and its nested `Value<T>` no longer conform to `Codable`, and `Value<T>` no longer carries the `where T: Codable` constraint. Encode or decode these types through your own representation if you were persisting them directly.
- `urlForTemporaryProfileImage(for:)` now returns an optional `URL?` instead of a non-optional `URL`; unwrap at the call site.

### Added Features

- **Task completion geofence**
- **PIN verification on task completion**

### Added

- Geofence configuration on `Onfleet.Organization.ApplicationConfiguration.Geofence`: `radiusMeters`, `taskTypes`, `requirementLevel`, and a `.default` configuration. `RequirementLevel` is `off`, `warn`, `block`, or `unknown(Int)` for forward compatibility.
- `GeofenceAttempt` (`type`, `location`, `timestampMs`, and an `AttemptType`) records where and when a completion was attempted. Completion details expose `geofenceAttempts` and `completedWithGeofenceWarning`, and completed-task history carries its own `CompletedTask.CompletionDetails.GeofenceAttempt` with a `location` / `timestamp` / `type` triple.
- PIN support: `Onfleet.Task.PinVerification` (`hash`, `salt`) for local verification without sending the PIN, a `pin` completion requirement on `Onfleet.Task.CompletionRequirement`, a tri-state `pin: Bool?` on the requirement models, and `pinVerified: Bool?` on completion details and completed-task history.
- `Onfleet.BulkTask` model, exposed both as `bulkTasks: [Onfleet.BulkTask]?` and as an observable `ModelProperty<[Onfleet.BulkTask]?>`, with `linkedTaskDestination`, `linkedTaskRecipient`, `orderId`, and `pickUpTask` for grouping orders collected together.
- `loadImageData(at:)` — an `async throws` accessor returning image `Data` for a `FileLocation`.
- Atomic keychain insertion: `KeychainDataStoreAtomicAddProtocol` with `addIfAbsent(_:for:)`, which writes only when the key is absent and otherwise throws `KeychainDataStoreAtomicAddError.duplicateItem` or `.operationFailed(status:)`.

### Changed

- The shipped framework no longer bundles Core Data model resources for the content, location, attachments, statistics, and synchronization stores, following the move to Realm (see Breaking Changes for the on-device data consequences).
- `GenericPasswordKeychain` now conforms to `Sendable`, and `Onfleet.Keychain` conforms to the new `KeychainDataStoreAtomicAddProtocol`.

## [0.43] - 2026-03-12

### Breaking Changes

- The minimum supported iOS version is now iOS 16 (previously iOS 13). Integrators must build against iOS 16 or later.
- `DriverContext.tasksManager` now returns `any TasksManagerProtocol` (formerly `TasksManaging`, then `OnfleetTasksManaging`). The task and driver manager protocols were migrated to a unified, `Sendable` `…ManagerProtocol` family (`TasksManagerProtocol`, `DriverManagerProtocol`, `RoutePlansManagerProtocol`, `OrganizationManagerProtocol`, `DutyStatusManagerProtocol`); update references to the old protocol names.
- `CompletedTask.pickupTask: Bool` has been replaced by `CompletedTask.type: TaskType` (cases `pickUp`, `dropOff`, `end(at:)`, `unknown(Int)`). Replace reads of `pickupTask` with `type` (use `type.isPickUp` for the previous boolean).
- `Recipient.name` and `Recipient.notes` changed from `String?` to `OverrideableProperty<String?>`; read `.value` to obtain the underlying optional string.
- Task completion requirements are now tri-state: `photo`, `signature`, and `notes` on `Onfleet.Task.Requirements` (and the related organization/legacy requirement models) changed from `Bool` to `Bool?`, distinguishing "not configured" from "not required". Update code that reads these as non-optional booleans. ([Proof of Delivery](https://support.onfleet.com/hc/en-us/articles/10348848090644-Proof-of-Delivery))
- `CompleteTaskError` now conforms to `LocalizedError`, and the associated value of its `.internal` case changed: the nested `CompleteTaskError.InternalReason` enum was removed in favor of a shared `InternalReasonError`. Update pattern matches on `.internal(.missingData)` / `.internal(.synchronization(_:))` to match `.internal(_:)` and inspect the new `InternalReasonError`. `StartTaskError`, `DutyStatusError`, `UpdateProfileError`, and `SelfAssignError` were realigned to the same `InternalReasonError`.
- The legacy tasks content provider's `tasks` published property has been renamed to `availableTasks`. Update observers of `tasks` to use `availableTasks`.

### Added Features

- **Custom fields** ([Custom Fields](https://support.onfleet.com/hc/en-us/articles/21799942217748-Custom-Fields))
- **Route plans** ([Route Plans](https://support.onfleet.com/hc/en-us/articles/25492148360596-Route-Plans))
- **Self-assign tasks** ([Self-Assign Tasks & Routes](https://support.onfleet.com/hc/en-us/articles/360041740172-Self-Assign-Tasks-Routes))
- **End-of-route task types** ([End Route / Return to Hub](https://support.onfleet.com/hc/en-us/articles/34992206461716-End-Route-Return-to-Hub))
- **Route load & bulk pick-up task types**
- **Hidden requirement state**
- **Custom task completion requirements** ([Proof of Delivery](https://support.onfleet.com/hc/en-us/articles/10348848090644-Proof-of-Delivery))
- **Custom completion reasons** ([Custom Task Completion Reasons](https://support.onfleet.com/hc/en-us/articles/9382652814228-Custom-Task-Completion-Reasons))
- **Age attestation** ([Complete a Task](https://support.onfleet.com/hc/en-us/articles/10373142665364-Complete-a-Task#h_01GGAK84GT77TGWRK5GHTH065X))
- **Order short id**
- **Completed-task PII setting** ([Remove PII from Driver Task History](https://support.onfleet.com/hc/en-us/articles/38159626547348-Remove-Personally-Identifiable-Information-PII-from-Driver-Task-History))

### Added

- Tasks expose their custom fields through the public `CustomField` model, with a typed `CustomField.Value` (boolean, integer, decimal, date, URL, single- and multi-line text, and a `checklist` of `ChecklistItem` values) and per-field `Context`; included in the completed-task representation and kept current from live updates.
- `Onfleet.RoutePlan` model — its state, vehicle type, scheduled/actual start–end times, planned distance/duration, and an ordered list of nested `RoutePlan.Task` entries (each with its own state and `type`). Route plans are provided through `DriverContext.routePlansManager` (a `RoutePlansManagerProtocol`) via the `activeRoutePlans` / `assignedRoutePlans` / `availableRoutePlans` streams; `Onfleet.Task` / `Legacy.Task` expose the associated `routePlan`.
- `Onfleet.Driver.selfAssignableTasks` surfaces the tasks a driver can claim.
- `Onfleet.TaskType.end(at:)` with `EndAt.hub` (end at a hub) and `EndAt.driverAddress` (end at the driver's address).
- `Onfleet.TaskType.routeLoad` (loading at a hub) and `Onfleet.TaskType.bulkLoadPickup` (grouping two or more pickups from the same address), with helpers `isRouteLoad`, `isBulkLoadPickup`, and `requiresBulkVerification`.
- `photo`, `signature`, and `notes` on `Onfleet.Task.Requirements` (and the organization/legacy requirement models) are now `Bool?`; `nil` means the requirement is hidden / not configured (see Breaking Changes for the migration).
- `Onfleet.CustomRequirement` type (`Visibility` — `api` / `admin` / `worker` — a `ValueType` including a `checklist` value type, `Value`, `Text`, and `key`) and a `customRequirements` collection on `Onfleet.Task`, plus an `Onfleet.Task.CompletionRequirement` model. Task completion can now fail with `CompleteTaskError.validation([ValidationFailure])`, reporting `missingRequired` / `typeMismatch`.
- `Onfleet.Organization.packageCompletionReasons` (and `getPackageCompletionReasons()`); each entry is an `Organization.CompletionReason` with a `completionStatus`.
- `attestationAge` on `TaskCompletionDetails`, `Onfleet.Task.Requirements`, and `Legacy.Task.Requirements`.
- `Onfleet.Task.orderShortId` on the public task model.
- `shouldHideCompletedTaskPII` on `Onfleet.Organization` and the `DriverManaging` provider.
- `merchantName` on `Onfleet.Task` / `Legacy.Task` and `CompletedTask`; `serviceTime` on `Onfleet.Task` / `Legacy.Task` (with `getServiceTime()` on `Legacy.Task`).
- `Onfleet.StructuredValue` — a public, read-only structured value type for arbitrary nested configuration data, queryable by subscript. `Onfleet.Organization` exposes `config`, `driverAppConfig`, and `enabledFeatures` as `StructuredValue`, and `Onfleet.Organization.Billing` exposes `commConfig` and `overrides`.
- `Onfleet.AccountsEvent` (`LogoutReason`, `InvitationResponse`, `RemoveReason`), `Onfleet.Account` (`InvitationStatus`), and `LoginDetails`; `DriverProfileDetails` with a nested `Vehicle` and factories (`.car`, `.truck`, `.motorcycle`, `.bicycle`, `.none`); `Onfleet.DataAvailabilityEvent` and the `DriverManaging` provider.
- `pendingTask` and `pendingImageUpload` streams expose `Onfleet.PendingTask` and `Onfleet.PendingImageUpload` for tasks and uploads that are not yet synchronized.
- `Onfleet.Organization.enabledFeaturesConfiguration` — an `EnabledFeaturesConfiguration` (including a `fairmatic` flag).
- `Onfleet.ProcessingType.isRealized` convenience property.
- Required-barcode models (`Onfleet.RequiredBarcode` / `Legacy.BarcodeRequest`) expose `id`, a `noBarcode` flag, and task association (originating task ID and drop-off task); `barcodeScanning` and `allowManualPackageVerification` flags on the organization configuration; `TaskCompletionDetails.Barcode` carries `id`, `data`, `symbology`, `wasRequested`, and an optional `Failure` (`reasonID`, `notes`); age-verification scanning reads both MRZ text and barcodes.
- `DriverContext.dutyStatusManager` (a `DutyStatusManagerProtocol`) exposes the `dutyStatus` stream and `setDutyStatus(…)`.

### Changed

- `ApplicationConfig` was reshaped (typed `ApplicationGroupIdentifier`, a `keychainSharing` access group, and a throwing `ApplicationConfigError`). Review your `ApplicationConfig` construction against the updated initializer.
- SDK error types now conform to `LocalizedError` and provide `errorDescription` for user-facing messages.
- Task completion requirements (photo, signature, notes) are evaluated using the pickup-style rule, so route-load tasks are treated like pickups. ([Proof of Delivery](https://support.onfleet.com/hc/en-us/articles/10348848090644-Proof-of-Delivery))
- Conformance additions: `Onfleet.BarcodeRequest` (`Hashable`, `Sendable`) and `Onfleet.LocationAccuracyPermission` (`Sendable`).

### Fixed

- Resolved a SIGBUS crash that could occur while the SDK forwarded location updates.
- Fixed crashes encountered on connection problems and when the active account changed.
- Fixed claiming of linked tasks. ([Self-Assign Tasks & Routes](https://support.onfleet.com/hc/en-us/articles/360041740172-Self-Assign-Tasks-Routes))
- Fixed the complete-task button on iPad.
- Corrected handling of optional overrideable properties on public models.
- Corrected the transformation of worker vehicles between received and stored representations.

## [0.17.2] - 2023-11-29

### Fixed

- driverAvailable provides correct value when drive has got logged out

## [0.16] - 2023-04-26

### Added

- new flag `haveToRespectTasksOrder` for `Organization` model and `DriverManaging` interface

### Changed

- `isTaskOrderEnforced` was renamed into `shouldRespectTasksOrder`

### Notes

- `isTaskOrderEnforced` will be removed in future release!

## [0.15] - 2023-04-01

### Added

- support to define notes for success and failure completion results
- support to specify optional App group definition
- support to specify optional Keychain sharing access group definition
- `DriverManaging` selfAssign function now takes a list of tasks to be self-assigned

### Changed

- conformance to localized error for SDKs errors definitions
- data fetching mechanism
- small access control definitions for models
- models don't have any longer getter for specific properties
- deinitialization now has proper clean up to reduce memory footage
- init function now accept `AppConfig` definition instead of `Config`

### Fixed

- automatic fetching data
- closing session when there is no proper connection
