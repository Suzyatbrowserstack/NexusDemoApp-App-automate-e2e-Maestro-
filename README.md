# Nexus Demo: Maestro on BrowserStack

Maestro flows for the Nexus Demo Android app (`com.demobank.app`), run on BrowserStack App Automate with App Accessibility (WCAG 2.2 AA).

```
android/        flows 00 to 17
subflows/       shared steps (open_hub)
config.yaml     Maestro config
.github/workflows/
  maestro-run.yml            reusable: runs one flow on BrowserStack
  maestro-NN-<name>.yml      one workflow per flow (18 files)
  browserstack-maestro-a11y.yml   all flows in one go
```

## Setup (once)

1. **Settings > Environments**: create an environment named `GA` and add secrets `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY`.
2. **Settings > Secrets and variables > Actions > Variables**: add `BROWSERSTACK_APP_URL` (the `bs://...` id of the app on **your** account), or commit the APK at `app/NexusDemo-videofix.apk`.
3. Optional, for camera flows: variables `BROWSERSTACK_IMAGE_MEDIA_ID` and `BROWSERSTACK_QR_MEDIA_ID` (the id after `media://`).

## Run

**One flow:** Actions tab > pick `Maestro NN_name` > **Run workflow**.
It also runs on push or pull request, but only when that flow, `subflows/` or the workflow files change.

**All flows:** run `Maestro on BrowserStack App Automate (with App Accessibility)`.

Results appear in the job summary and in App Automate and App Accessibility, under the project `NexusDemo A11y - <flow>`.

## Flows that need a device capability

Set automatically by each flow's workflow.

| Flow | Capability |
|---|---|
| 03, 12 biometric | `enableBiometric` |
| 08 network low | `networkProfile: 2g-gprs-lossy` |
| 09 gps | `gpsLocation: 48.8566,2.3522` |
| 16 video | `enableCameraImageInjection` |
| 02 image injection | camera injection + image media id |
| 05, 13 barcode | camera injection + QR media id |

If a media id is missing, those flows still run, with a warning and no injected image.

To change the device, WCAG level or timeout, edit `env:` in `maestro-run.yml`. To change a flow's capabilities, edit `capabilities` in its own workflow file.

## Run from the command line

```sh
export BROWSERSTACK_USERNAME="<user>" BROWSERSTACK_ACCESS_KEY="<key>"
API=https://api-cloud.browserstack.com/app-automate/maestro/v2

# 1. upload app, copy app_url
curl -u "$BROWSERSTACK_USERNAME:$BROWSERSTACK_ACCESS_KEY" -X POST "$API/app" -F "file=@NexusDemo-videofix.apk"

# 2. zip flows (needs one visible parent folder) and upload, copy test_suite_url
mkdir -p suite/flows && cp -R android subflows config.yaml suite/flows/
(cd suite && zip -r flows.zip flows)
curl -u "$BROWSERSTACK_USERNAME:$BROWSERSTACK_ACCESS_KEY" -X POST "$API/test-suite" -F "file=@suite/flows.zip"

# 3. start a build
curl -u "$BROWSERSTACK_USERNAME:$BROWSERSTACK_ACCESS_KEY" -X POST "$API/android/build" \
  -H "Content-Type: application/json" -d '{
    "app": "<app_url>", "testSuite": "<test_suite_url>",
    "project": "NexusDemo A11y", "devices": ["Samsung Galaxy S23-13.0"],
    "networkLogs": true, "testObservability": false, "accessibility": true,
    "accessibilityOptions": {"wcagVersion": "wcag22aa",
      "includeIssueType": {"bestPractice": true, "needsReview": false}},
    "execute": ["android/01_hub_tiles.yaml"]
  }'
```

`testObservability` must be `false`, or accessibility reports are not generated. Drop `execute` to run every flow. Check a build with `GET $API/builds/<build_id>`.


## Known issues

- `00_explore` fails at the `standalone_item_network` scroll step.
- `08_network_low` has failed at `assertVisible "Low network.*"` even with the 2G profile.
- `03` and `12` fail unless `enableBiometric` is set.
