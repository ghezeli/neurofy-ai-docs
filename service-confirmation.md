# Neurofy Service Confirmation

Service confirmation records when a restroom unit or trailer was cleaned. A company schedule generates the expected cleaning tasks. A valid nLink or BLE read supplies evidence of the work. Each distinct service read either completes one matching task or records one `unscheduled_service`.

This guide describes the business rules from the November 30 and December 1, 2026 product decisions. Later decisions take precedence where earlier answers or QA examples differ.

## Assets, devices, and company ownership

| Entity | Role in service confirmation |
| --- | --- |
| Restroom unit and restroom trailer | Assets that receive cleaning. Their nTags identify the serviced asset. |
| Service truck | Takes the crew to the serviced asset. More than one truck can participate. Truck information is for display and does not determine which task matches. |
| nLink | Installed only on service trucks. A truck can have `nlink_1` and `nlink_2`. An nLink reads the restroom asset's tag and supplies the event time, truck context, and location when available. |
| BLE (`bleBeacon`) | App-based confirmation. One valid BLE read is sufficient even without a truck association. Leave the truck field empty if BLE provides none. |
| nTrack | Monitoring for units and trailers. Its events are outside the service-confirmation flow. |

Assets, devices, schedules, and tasks belong to a company. Validate that evidence belongs to the serviced asset's company before it can affect task matching, confirmation, or asset location. Reject cross-company reads and record the reason. A valid tag by itself does not establish company ownership.

## Schedules and generated tasks

A company admin creates a schedule for one or more units or trailers. The schedule specifies the assets, eligible weekdays, `start_date`, `end_date`, and how many times per day each asset should be serviced (`times_per_day`). `cleaning` is the current service type.

- On creation, dates may start from today in the company's timezone. The end date must be at least one calendar day after the start date. The creation date restrictions do not apply to updates for now.
- The end date is inclusive through 23:59 company-local time. No tasks are generated outside the schedule's date range.
- An asset cannot belong to two schedules, even with separate date ranges. One schedule can contain multiple assets.
- For each eligible asset and date, generate `times_per_day` separate tasks. Each task has a `scheduled_for` date, with no planned time window. Tasks on the same asset and date have equal priority and need no occurrence number.

| Schedule state or condition | Expected behavior |
| --- | --- |
| `active` with eligible dates | Generate applicable scheduled tasks. |
| `active` with no eligible future dates, before expiry | The schedule can stay active and generates no new tasks. |
| End date has passed | Make the schedule `inactive`. |
| `inactive` | Daily sync skips the schedule. Becoming inactive alone leaves existing tasks untouched. Normal missed-task processing still follows each task's own date. |
| Reactivated | Sync generates future tasks only, within the schedule's current range. |
| `archived` | Archive the schedule and its still-`scheduled` tasks. Preserve other task statuses and history. Archived schedules cannot be restored. |

### Synchronization and retry

- Schedule creation and edits trigger sync. Sync also runs daily and can be initiated by an admin through the supported sync flow. Asset, weekday, date, and frequency changes are reflected in the regenerated tasks.
- When regenerating an eligible schedule, archive its related tasks that are still `scheduled`, then rebuild the scheduled set from the current schedule. This applies on each regeneration, including when the schedule configuration is unchanged. Removed assets and excluded dates get no replacements.
- Preserve tasks that already have another business status. The separate missed-task step changes overdue `scheduled` tasks to `missed` after their `scheduled_for` date is past in the company timezone.
- The two steps can run in either order if their task sets are disjoint. If the regeneration step would archive an overdue `scheduled` task that should become `missed`, protect that task from archival or mark it missed first.
- After a failed sync, the next run reconciles by archiving and rebuilding again. The resulting active set must contain the intended number of occurrences, with no extras from the failed run. Record an event and issue a notification for the failure/retry handling. The delivery details still need definition.

## How a read confirms service

1. **Validate the source and ownership.** Accept a valid nLink or BLE read for the identified asset. Require the fields needed to identify the asset and event, including a valid tag and original timestamp. Reject incomplete reads and cross-company reads. GPS absence is handled separately below. Check that the device and asset are eligible for confirmation.
2. **Use the original event time.** Determine the service date in the company's timezone. An offline nLink or BLE device can buffer reads and send them when connectivity returns. A late upload still uses the original timestamp, which supplies the `performed_on` value for confirmed work. Retain the receipt time for audit. Matching works by local calendar date with no narrower time window.
3. **Check for retries or equivalent evidence.** A repeat of the same service event must have at most one business outcome. Keep historical evidence available for audit without letting it complete a second task or create another `unscheduled_service`.
4. **Match and complete one task.** Match by company, serviced asset, and the original event's local date against `scheduled_for`. A matching `scheduled` task becomes `serviced`. If a matching task is already `missed` because the upload was delayed, a read proving that the work happened on its original scheduled date can still move it to `serviced`. If several tasks are eligible, any one can be selected. A separate valid read for separate work can complete another eligible task.
5. **Record unmatched work.** If the distinct valid read has no eligible match, the system creates one `unscheduled_service`. This includes work actually performed on a later date when there is no eligible task for that date. A rejected or duplicate read does not create an unscheduled service.

### Location, attachments, and trucks

- Use trustworthy GPS as evidence on the service record and for asset location when applicable. There is no geofence. The confirmation match uses the asset and original service date rather than proximity to a registered location.
- With missing or uncertain GPS, continue confirmation if the read is otherwise valid. Keep the saved asset location as it is. This is the current policy and can be revisited.
- Asset location history is time-based. Ignore a location update older than the latest saved location. It still belongs in the source evidence, and the read can still be evaluated for confirmation.
- Photo, voice, and video are optional. Voice/video can be downloaded as proof when supplied. Company admins and support admins cannot replace or remove the attached evidence. A permanent retention period for optional files has not been specified.
- A truck field may be prefilled or populated from the read. Show the truck that actually performed the work when known. A planned truck mismatch does not disqualify an otherwise valid read. BLE can confirm with the field empty. nLink still requires its valid truck source context. Technician and user assignment are outside the current flow.

## Task statuses and admin actions

| Status | Meaning and supported paths |
| --- | --- |
| `scheduled` | A pending generated occurrence. Valid matching evidence can move it to `serviced`. An overdue occurrence becomes `missed`. Schedule regeneration or archival can archive a still-`scheduled` occurrence. |
| `serviced` | Device evidence confirms the scheduled work. Sync preserves the record. Any future correction needs a dedicated, approved flow. |
| `missed` | The scheduled date passed before confirmation. A late upload proving same-day work can move it to `serviced`. The approved link flow can move it to `delayed` when later work is recorded separately. |
| `unscheduled_service` | A distinct valid read recorded work with no matching task. Linking it to a missed task leaves its own status unchanged. |
| `delayed` | An existing missed task whose completion was credited through a link to a later `unscheduled_service`. Both records remain in history. |
| `request` | A future workflow for work outside the schedule, such as a repair request. It is outside today's device-based confirmation. |

### Link later work to a missed task

A company admin uses the approved link flow to pair one existing `missed` task with one existing, unlinked `unscheduled_service` from the same company. The flow changes the existing missed record to `delayed` and saves a reference in both directions. The unscheduled record retains its status. The pairing is one-to-one. The flow records the action and sends the required notification. Completing later work and uploading same-day evidence late are separate cases.

### Permissions and history

- Company admins and support admins cannot manually create service tasks or directly change task status through the UI or API. Schedule management and invoking the approved link flow are allowed actions for authorized company admins. The flow itself applies the validated change.
- Where a status change requires a dedicated flow, that flow must enforce the approved checks and balances and produce both an event or audit record and the required notification.
- Archiving is a soft deletion. Archived tasks are hidden from normal API and UI access and can be viewed by administrators. Permanent deletion of archived tasks is a separate manual administrator action for later. Normal sync uses archival.
- Preserve historical statuses outside the scheduled-task rebuild, as well as raw evidence and decisions needed to explain which read was authoritative. Historical duplicates can remain available for audit without representing additional confirmations.

## Duplicate reads and concurrent processing

The business requirement is one authoritative outcome per distinct service event and at most one confirmation per task, even when the device retries, two reads arrive together, or nLink and BLE report the same physical service.

The implementation approach discussed is to use the device-log `hashcode` (checksum) with source identity to detect exact retries, and to claim a task atomically so concurrent processing cannot complete the same task twice. Classifying equivalent events across nLink and BLE is a separate check because two sources can produce different checksums for the same work. If the reads represent separate work, each may claim a different eligible task. If a distinct valid event arrives after all eligible tasks are claimed, it records one unscheduled service. Exact cross-source equivalence criteria and how duplicate or conflicting evidence is labeled are still open.

## Examples

| Scenario | Expected result |
| --- | --- |
| `times_per_day = 3` and one valid read arrives for that asset and date | One task becomes `serviced`. The other two remain eligible, with equal priority. |
| The exact same read is retried while another task is eligible | The retry adds no task, confirmation, or unscheduled service. |
| A valid BLE read has no truck and no usable GPS | It can confirm an eligible task, with the truck field empty and the saved asset location untouched. |
| Work happened Monday, but the device uploads Tuesday after the Monday task became `missed` | Match the original Monday timestamp in the company's timezone. The matching task can become `serviced`. |
| Work actually happened Tuesday and there is no Tuesday task | Create `unscheduled_service`. If the admin later links it to Monday's missed task, Monday becomes `delayed` and both records point to each other. |
| A valid-looking tag read belongs to another company | Reject it with a cross-company reason before it affects confirmation or location. |

## Deferred or still to define

- Repair (`repair_issue`), suction, other service types, and the `request` workflow are future work. Technician and user assignment are out of scope today.
- The complete transition matrix, any correction or void flows, and their authorization and review rules still need definition. Direct task changes by admins remain prohibited.
- Specify cross-source duplicate detection, conflict handling and audit labels, and the checks that distinguish a true second service from repeat evidence.
- Specify notification recipients, channels, and triggers for the approved flows and sync failure/retry handling.
- Define optional evidence retention, permanent-delete safeguards, and any change to the current missing/uncertain GPS policy.

## Source decisions

- November 30 product discussion on assets, devices, schedules and statuses, including the distinction between an offline upload of same-day work and work actually done later.
- November 30 numbered answers on schedule expiry, asset exclusivity, date validation, task priorities, admin permissions, and archival.
- December 1 numbered corrections on company timezone, cross-company rejection, missing or uncertain GPS, admin permissions, duplicate checks, and notification plus event requirements.
