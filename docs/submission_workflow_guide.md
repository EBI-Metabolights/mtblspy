# MetaboLights Submission Workflow Guide

This guide shows the `mtbls` commands in the order most users need them: authenticate, configure, prepare templates, create a study, upload metadata, upload data, and validate. It also includes a full command reference with required arguments and optional switches.

## Quick Command Map

```text
mtbls
|-- auth
|   |-- login
|   `-- logout
|-- config
|   |-- set
|   `-- show
`-- submission
    |-- templates
    |   |-- study-creation-input
    |   |-- isa-tab-file
    |   `-- result-file
    |-- create
    |-- list
    |-- ftp-credentials
    |-- compress-data-files
    |-- check-folders
    |-- metadata-upload
    |-- data-upload
    |-- delete
    |   `-- metadata
    |-- clean-ftp-temp-files
    `-- validate
```

## End-To-End Submission Workflow

### Basic Submission Steps

Use this path when you already have valid local ISA-Tab metadata and data files.

| Step | Command | Purpose |
| --- | --- | --- |
| 1 | `mtbls auth login` | Authenticate with MetaboLights. |
| 2 | `mtbls submission create` | Create a provisional study from `study_input.json`. |
| 3 | `mtbls submission check-folders [--study-id STUDY_ID] --metadata-files-path PATH --data-files-path PATH -o REPORT.json` | Check local metadata and data folder prerequisites. |
| 4 | `mtbls submission metadata-upload STUDY_ID -p PATH` | Upload ISA-Tab metadata files. |
| 5 | `mtbls submission data-upload STUDY_ID --data-files-root-path PATH` | Upload data files to private FTP. |
| 6 | `mtbls submission delete metadata STUDY_ID --files FILES` | Delete selected uploaded metadata files only when they are not referenced by active study metadata. |
| 7 | `mtbls submission validate STUDY_ID --remote-validation --sync-data-files` | Index uploaded data and run server-side validation. |

```bash
mtbls auth login
mtbls submission create --input-file ./study_input.json -o create_response.json
mtbls submission check-folders --study-id MTBLSxxx --metadata-files-path ./MTBLSxxx --data-files-path ./MTBLSxxx/FILES -o folder_check_report.json
mtbls submission metadata-upload MTBLSxxx -p ./MTBLSxxx -o metadata_upload_response.json
mtbls submission data-upload MTBLSxxx --data-files-root-path ./MTBLSxxx/FILES -o data_upload_response.json
mtbls submission validate MTBLSxxx --remote-validation --sync-data-files -o validation_report.json
```

Example metadata upload success output:

```json
{
  "status": "success",
  "uploaded_files": ["i_Investigation.txt", "s_MTBLSxxx.txt"],
  "skipped_files": [],
  "message": "Uploaded 2 metadata file(s) for MTBLSxxx.",
  "errors": []
}
```

Example upload failure output:

```json
{
  "status": "failed",
  "message": "Metadata upload failed for 1 file(s).",
  "errors": [
    "i_Investigation.txt: HTTP 400 - There is no study."
  ]
}
```

## Advanced Scenario

Use this path when you want repeatable pipeline output, custom endpoints, template downloads, local validation, compression, and FTP cleanup.

```bash
# 1. Configure an endpoint once.
mtbls config set --base-url https://www.ebi.ac.uk/metabolights/ws
mtbls config show -o mtbls_config.json

# 2. Create the study-creation input.
mtbls submission templates study-creation-input -o ./study_input.json

# 3. Create the provisional study and save the response.
mtbls submission create --input-file ./study_input.json -o create_response.json

# 4. Replace MTBLSxxx with the returned accession. Download its investigation,
# then download templates for metadata that does not exist yet.
mtbls submission download MTBLSxxx metadata --files i_Investigation.txt --target-path ./MTBLSxxx
mtbls submission templates isa-tab-file sample --target-path ./MTBLSxxx --override-current
mtbls submission templates isa-tab-file assay --template-name LC-MS --target-path ./MTBLSxxx --override-current
mtbls submission templates result-file --file-type maf --template-name MS --target-path ./MTBLSxxx --override-current

# 5. Optional: compress Agilent .d directories before upload.
mtbls submission compress-data-files MTBLSxxx --study-path ./MTBLSxxx --update-metadata

# 6. Check local metadata and data folder prerequisites.
mtbls submission check-folders \
  --study-id MTBLSxxx \
  --metadata-files-path ./MTBLSxxx \
  --data-files-path ./MTBLSxxx/FILES \
  -o folder_check_report.json

# 7. Upload only selected metadata files.
mtbls submission metadata-upload MTBLSxxx \
  --metadata-files-path ./MTBLSxxx \
  --selected-files i_Investigation.txt,s_MTBLSxxx.txt \
  -o metadata_upload_response.json

# 8. Clean temporary FTP artifacts from interrupted uploads, then upload data.
mtbls submission clean-ftp-temp-files MTBLSxxx -o ftp_cleanup_response.json
mtbls submission data-upload MTBLSxxx \
  --data-files-root-path ./MTBLSxxx/FILES \
  --skip-empty-folders tmp \
  -o data_upload_response.json

# 9. Validate locally first, then remotely.
mtbls submission validate MTBLSxxx \
  -p ./MTBLSxxx \
  --data-files-root-path ./MTBLSxxx/FILES \
  --validation-input-path local_validation_input.json \
  -o local_validation_report.json

mtbls submission validate MTBLSxxx \
  --remote-validation \
  --sync-data-files \
  --max-polls 180 \
  --poll-interval 10 \
  -o remote_validation_report.json
```

## Output And Pipeline Notes

| Behavior | Detail |
| --- | --- |
| JSON output | Commands that return JSON print JSON to stdout. Use `-o/--output` to save it as a file. |
| Filename-only `-o` | Saved under the command's default cache/data folder. Use `./path/file.json` or an absolute path to control location. |
| Failure output | Upload commands return the same JSON structure on success and failure: `status`, `message`, `errors`, and command-specific file lists. |
| Progress bars | `data-upload` shows a `tqdm` progress bar only in interactive terminals and writes it to stderr. JSON on stdout remains clean. Disable with `--no-progress`. |
| Study IDs | Commands normalize study IDs to uppercase, for example `mtblsxxx` becomes `MTBLSxxx`. |

## Workflow Reference

### Top-Level CLI

#### `mtbls`

```bash
mtbls --help
mtbls --version
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--version` | No | Option | Print the installed `mtblspy` version. |
| `-h`, `--help` | No | Option | Show help for any command or subcommand. |

#### Command groups

| Group | Purpose |
| --- | --- |
| `mtbls auth` | Login and logout commands. |
| `mtbls config` | Persistent runtime configuration commands. |
| `mtbls submission` | Study creation, templates, download, upload, FTP, validation, and debugging commands. |
| `mtbls submission templates` | Template download and sample input helpers. |

### 1. Authentication

#### `mtbls auth login`

Authenticate with MetaboLights.

```bash
mtbls auth login --user user@example.org --password 'secret'
```

Or sign in with an existing submission API JWT token:

```bash
mtbls auth login --jwt-token "$MTBLS_JWT_TOKEN"
```

A submission command with `--jwt-token "$MTBLS_JWT_TOKEN"` imports the token into the managed login by default. Add `--stateless` to [use the JWT directly](#use-a-jwt-without-saving-a-login).

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--user`, `--username` | No | Option | MetaboLights username or email. If omitted, prompts interactively. |
| `--password` | No | Option | MetaboLights password. If omitted, prompts interactively. |
| `--jwt-token` | No | Option | Existing submission API JWT token. When provided, username and password are not required. |
| `--base-url` | No | Option | API base URL for this login. Defaults to `MTBLS_BASE_URL` or the saved/default server. |
| `--refresh-token` | No | Option | Refresh token accompanying the JWT. Environment: `MTBLS_REFRESH_TOKEN`. |
| `--issuer` | No | Option | OAuth realm URL; defaults to the selected server. Environment: `MTBLS_OIDC_ISSUER`. |
| `--client-id` | No | Option | OAuth client ID; defaults to the JWT's authorized party or the legacy client. Environment: `MTBLS_OIDC_CLIENT_ID`. |
| `--token-file` | No | Option | Reuse an existing MCP sign-in session. Environment: `MTBLS_TOKEN_FILE`. |
| `--non-interactive` | No | Flag | Fail instead of prompting for missing credentials. Environment: `MTBLS_NON_INTERACTIVE=1`. |

For a pipeline login, set `MTBLS_JWT_TOKEN` and `MTBLS_REFRESH_TOKEN` in the
environment, then run:

```bash
mtbls auth login --base-url https://www.ebi.ac.uk/metabolights/ws --non-interactive
```

To reuse an MCP login instead:

```bash
mtbls auth login \
  --base-url https://www.ebi.ac.uk/metabolights/ws \
  --token-file /absolute/private/path/to/mcp-login.json \
  --non-interactive
```

Access tokens refresh automatically when a valid refresh token is available.
Expired or revoked sessions require another login. For later CI jobs, obtain
fresh credentials or reuse a valid sign-in session.

Example output:

```text
Logging in with https://www.ebi.ac.uk/metabolights/ws...
Login successful.
```

#### Use a JWT without saving a login

Use `--stateless --jwt-token TOKEN` on submission commands that connect to MetaboLights. For `submission validate`, also pass `--remote-validation`. mtblspy sends the JWT as an `Authorization: Bearer` header on each authenticated API request. It does not log in, read or write saved credentials, exchange the token, or refresh it. If the API rejects it, provide a fresh JWT that the target server accepts.

Choose the server with `--base-url` or the command's endpoint option. When omitted, mtblspy uses `MTBLS_BASE_URL` and then the built-in development URL. Stateless mode skips the saved server configuration.

```bash
mtbls submission templates study-creation-input --no-overwrite -o study_input.json
# Edit study_input.json with your study details and review the agreements.
mtbls submission create --base-url "$MTBLS_BASE_URL" \
  --stateless --jwt-token "$MTBLS_JWT_TOKEN" \
  --input-file ./study_input.json -o create_response.json
```

In Python, pass the token as `stateless_jwt` when constructing the client. After installing mtblspy, set `MTBLS_BASE_URL` and `MTBLS_JWT_TOKEN` in the environment before running this example.

```python
import json
import os
from pathlib import Path

from mtblspy.commands.submissions.client import (
    SubmissionClient,
    save_sample_study_input,
)

study_file = Path("study_input.json")
if not study_file.exists():
    save_sample_study_input(output_path=study_file, overwrite=False)

input("Edit and save study_input.json, then press Enter to create the study: ")

client = SubmissionClient(
    base_url=os.environ["MTBLS_BASE_URL"],
    stateless_jwt=os.environ["MTBLS_JWT_TOKEN"],
)
response = client.create_study(study_file)
Path("create_response.json").write_text(
    json.dumps(response, indent=2) + "\n", encoding="utf-8"
)
```

#### `mtbls auth logout`

Sign out of MetaboLights.

```bash
mtbls auth logout
mtbls auth logout --all
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--base-url` | No | Option | API base URL whose stored session should be cleared. |
| `--all` | No | Flag | Sign out of all known server sessions. Cannot be combined with `--base-url`. |

Production, development, and locally registered servers are included. For an older
custom server that has not been registered, use `--base-url` explicitly.
Environment credentials and the MCP sign-in remain active independently.

### 2. Configuration

#### `mtbls config set`

Save a default MetaboLights REST API base URL.

```bash
mtbls config set --base-url https://www.ebi.ac.uk/metabolights/ws
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--base-url` | Yes | Option | Base URL saved for later commands. |

#### `mtbls config show`

Show the effective configuration.

```bash
mtbls config show
mtbls config show -o mtbls_config.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `-o`, `--output` | No | Option | Save configuration JSON to a file. |

Example output:

```json
{
  "base_url": "https://www.ebi.ac.uk/metabolights/ws"
}
```

### 3. Submission Templates

Templates help you start with valid study creation JSON and ISA-Tab files.

#### Download Study Creation Template

##### `mtbls submission templates study-creation-input`

Create an example `study_input.json`.

```bash
mtbls submission templates study-creation-input -o ./study_input.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `-o`, `--output` | No | Option | Output JSON path. Filename-only values are saved in the default data folder. |
| `--data-folder` | No | Option | Directory where `study_input.json` should be saved. |
| `--overwrite`, `--no-overwrite` | No | Option | Whether to overwrite an existing file. Default: `--overwrite`. |

Study creation example JSON:

```json
{
  "title": "Untargeted metabolomics analysis of example samples",
  "description": "Example study creation input for a MetaboLights provisional submission.",
  "selectedStudyCategories": ["Metabolomics"],
  "datasetLicenseAgreement": true,
  "datasetPolicyAgreement": true,
  "privacyPolicyAgreement": true,
  "publications": [],
  "relatedDatasets": [],
  "funding": [],
  "contacts": [
    {
      "firstName": "Jane",
      "lastName": "Submitter",
      "email": "jane.submitter@example.org",
      "affiliation": "Example Institute",
      "roles": ["submitter"]
    }
  ],
  "designDescriptors": [],
  "factors": [],
  "assays": [
    {
      "measurement": "metabolite profiling",
      "technology": "mass spectrometry",
      "platform": "LC-MS"
    }
  ]
}
```

#### Download ISA Metadata

##### `mtbls submission templates isa-tab-file FILE_TYPE`

Download an ISA-Tab metadata template.

```bash
mtbls submission templates isa-tab-file investigation --target-path ./MTBLSxxx
mtbls submission templates isa-tab-file sample --target-path ./MTBLSxxx
mtbls submission templates isa-tab-file assay --template-name LC-MS --target-path ./MTBLSxxx
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `FILE_TYPE` | Yes | Argument | One of `investigation`, `sample`, or `assay`. |
| `--template-name` | No | Option | Template name, for example `LC-MS`, `GC-MS`, or `NMR`. |
| `--version` | No | Option | Template version. |
| `--target-path` | No | Option | Directory or file path for the downloaded template. |
| `--override-current` | No | Flag | Overwrite the target file if it already exists. |
| `--mtbls-validation-endpoint` | No | Option | Validation API endpoint used to download templates. |

#### `mtbls submission templates result-file`

Download a result file template, usually a MAF assignment file.

```bash
mtbls submission templates result-file --file-type maf --template-name MS --target-path ./MTBLSxxx
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--file-type` | No | Option | Result template type. Default: `maf`. |
| `--template-name` | No | Option | Template name, for example `MS` or `NMR`. |
| `--version` | No | Option | Template version. |
| `--target-path` | No | Option | Directory or file path for the downloaded template. |
| `--override-current` | No | Flag | Overwrite the target file if it already exists. |
| `--mtbls-validation-endpoint` | No | Option | Validation API endpoint used to download templates. |

### 4. Study Creation

#### `mtbls submission create`

Create a provisional study from a JSON study creation request.

```bash
mtbls submission create --input-file ./study_input.json -o create_response.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `--input-file` | No | Option | Study creation input JSON. Default: `~/metabolights_data/submission/data/study_input.json`. |
| `--input-format` | No | Option | Input format. Currently `json`. |
| `-o`, `--output` | No | Option | Save the creation response as JSON. |

Example output:

```json
{
  "content": {
    "accession": "MTBLSxxx"
  },
  "message": "Study created successfully"
}
```

#### `mtbls submission list`

List studies created by the authenticated user.

```bash
mtbls submission list
mtbls submission list -o studies.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `-o`, `--output` | No | Option | Save the studies list as JSON. |

### 5. Download Existing Study Files

#### `mtbls submission download STUDY_ID metadata`

Download metadata already stored for a study. This is useful immediately after study creation because the server-generated investigation contains the assigned accession and the study-creation details.

Download only the investigation:

```bash
mtbls submission download MTBLSxxx metadata \
  --files i_Investigation.txt \
  --target-path ./MTBLSxxx
```

`--target-path` is a directory, not a destination filename. The example therefore creates `./MTBLSxxx/i_Investigation.txt`. Select several files with a comma-separated list, or omit `--files` to discover and download all ISA-Tab and result metadata referenced by the study:

```bash
mtbls submission download MTBLSxxx metadata \
  --files i_Investigation.txt,s_MTBLSxxx.txt \
  --target-path ./MTBLSxxx

mtbls submission download MTBLSxxx metadata \
  --target-path ./MTBLSxxx
```

Without `--target-path`, metadata is saved to `~/metabolights_data/submission/data/<study_id>`. The JSON response reports `downloaded_files`, `missing_files`, and `errors` separately.

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | MetaboLights study accession. |
| `--files` | No | Option | Comma-separated metadata filenames. Omit to download all discovered metadata. |
| `-o`, `--output`, `--target-path` | No | Option | Destination directory. |
| `--base-url` | No | Option | REST API base URL used to select credentials. |

#### `mtbls submission download STUDY_ID data`

Download data files from the study's private FTP area. Data can be large, so the command requires either selected files or folders with `--files`, or an explicit `--all`.

```bash
mtbls submission download MTBLSxxx data \
  --files raw/file1.raw,processed-results \
  --target-path ./MTBLSxxx/FILES

mtbls submission download MTBLSxxx data \
  --all \
  --target-path ./MTBLSxxx/FILES
```

Remote relative paths are preserved. Without `--target-path`, data is saved to `~/metabolights_data/submission/data/<study_id>/FILES`. `--files` and `--all` are mutually exclusive. Interactive terminals show progress on stderr; `--no-progress` disables it without changing the JSON result on stdout.

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | MetaboLights study accession. |
| `--files` | Conditional | Option | Comma-separated remote files or folders to download. |
| `--all` | Conditional | Flag | Download all data files; use with care for large studies. |
| `-o`, `--output`, `--target-path` | No | Option | Destination directory. |
| `--progress`, `--no-progress` | No | Option | Show or disable interactive progress. Default: `--progress`. |
| `--base-url` | No | Option | REST API base URL used to select credentials. |

### 6. Metadata Upload

#### `mtbls submission metadata-upload STUDY_ID`

Upload ISA-Tab metadata files to an existing provisional study.

```bash
mtbls submission metadata-upload MTBLSxxx -p ./MTBLSxxx -o metadata_upload_response.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | MetaboLights accession, for example `MTBLSxxx`. |
| `--default-submission-data-path` | No | Option | Parent folder for default metadata lookup. |
| `-p`, `--metadata-files-path`, `--metadata-path` | No | Option | Metadata folder or file. Defaults to `<default-submission-data-path>/<study-id>`. |
| `--mtbls-submission-endpoint` | No | Option | Override the configured API endpoint for this upload. |
| `--selected-files` | No | Option | Comma-separated metadata filenames to upload. |
| `-o`, `--output` | No | Option | Save upload parameters and result JSON. |

Before upload, mtblspy validates selected metadata filenames. Supported ISA-Tab upload names include `i_*.txt`, `s_<study_id>.txt`, `a_<study_id>.txt`, `a_<study_id>_*.txt`, `m_<study_id>.tsv`, and `m_<study_id>_*.tsv`. Sample, assay, and metabolite assignment filenames must match the `STUDY_ID` passed to `metadata-upload`; for example, `MTBLSxxx` accepts `s_MTBLSxxx.txt`, `a_MTBLSxxx_lc-ms.txt`, and `m_MTBLSxxx.tsv`.

#### `mtbls submission delete metadata STUDY_ID`

Delete selected uploaded ISA-Tab metadata files from an existing study. The API only deletes files that are not referenced by the active study metadata; referenced files such as active sample or assay files are rejected.

```bash
mtbls submission delete metadata MTBLSxxx --files i_Investigation.txt,s_MTBLSxxx.txt
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | MetaboLights accession, for example `MTBLSxxx`. |
| `--files` | Yes | Option | Comma-separated metadata filenames to delete. |
| `--base-url` | No | Option | MetaboLights REST API base URL used to select credentials. |

### 7. Data Preparation And Upload

#### `mtbls submission compress-data-files STUDY_ID`

Compress local Agilent `.d` directories to `.d.zip` and optionally update ISA-Tab references.

```bash
mtbls submission compress-data-files MTBLSxxx --study-path ./MTBLSxxx --update-metadata
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `STUDY_ID` | Yes | Argument | Study accession. |
| `-p`, `--study-path` | No | Option | Local study directory. Default: `~/metabolights_data/submission/data/<study-id>`. |
| `--files-path` | No | Option | Local data `FILES` directory. Default: `<study-path>/FILES`. |
| `--metadata-path` | No | Option | Local metadata directory. Default: `<study-path>`. |
| `--overwrite`, `--no-overwrite` | No | Option | Overwrite existing `.d.zip` files. Default: `--no-overwrite`. |
| `--update-metadata`, `--no-update-metadata` | No | Option | Update metadata references from `.d` to `.d.zip`. Default: `--update-metadata`. |
| `--remove-original` | No | Flag | Remove original `.d` directories after compression. |

#### `mtbls submission ftp-credentials STUDY_ID`

Show private FTP upload credentials for a study.

```bash
mtbls submission ftp-credentials MTBLSxxx -o ftp_credentials.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | Study accession. |
| `-o`, `--output` | No | Option | Save FTP credentials as JSON. |

#### `mtbls submission clean-ftp-temp-files STUDY_ID`

Delete temporary FTP upload artifacts left by interrupted mtblspy data uploads. This command is intended for cleanup before retrying a data upload and does not delete normal uploaded data files.

```bash
mtbls submission clean-ftp-temp-files MTBLSxxx -o ftp_cleanup_response.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | Study accession. |
| `--mtbls-submission-endpoint` | No | Option | Override the API endpoint used to fetch FTP credentials. |
| `-o`, `--output` | No | Option | Save cleanup parameters and result JSON. |

Example output:

```json
{
  "status": "success",
  "deleted_files": ["folder1/temporary_upload_artifact.raw"],
  "message": "Deleted 1 FTP temporary file(s) for MTBLSxxx.",
  "errors": []
}
```

#### `mtbls submission data-upload STUDY_ID`

Upload local data files to the private FTP area.

```bash
mtbls submission data-upload MTBLSxxx --data-files-root-path ./MTBLSxxx/FILES -o data_upload_response.json
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token`. |
| `STUDY_ID` | Yes | Argument | Study accession. |
| `--data-files-root-path` | Yes | Option | Local root directory containing files to upload. |
| `--selected-files` | No | Option | Comma-separated files or folders under the root to upload. Default: all files. |
| `--skip-uploaded-files` | No | Option | Comma-separated files or folders under the root to skip. |
| `--skip-empty-folders` | No | Option | Comma-separated empty folders under the root to skip. |
| `--mtbls-submission-endpoint` | No | Option | Override the configured API endpoint for this upload. |
| `-o`, `--output` | No | Option | Save upload parameters and result JSON. |
| `--progress`, `--no-progress` | No | Option | Show or disable the interactive upload progress bar. Default: `--progress`. |

Data upload notes:

| Behavior | Detail |
| --- | --- |
| Existing remote file | Skipped when the remote path and file size match the local file. |
| Interrupted upload cleanup | Use `clean-ftp-temp-files` before retrying an interrupted upload. |
| Progress | Progress is item-based and shown on stderr only in interactive terminals. |

Example output:

```json
{
  "status": "success",
  "uploaded_files": ["raw/file1.raw"],
  "skipped_files": ["raw/file2.raw"],
  "missing_on_local": [],
  "message": "Uploaded 1 data file(s) or folder(s) for MTBLSxxx.",
  "errors": []
}
```

#### `mtbls submission check-folders`

Check local metadata and data folders against MetaboLights submission prerequisites before upload. This command checks metadata filename formats, referenced metadata/data files, and local data file/folder standards. Use `mtbls submission validate` for ISA-Tab content completeness and rule validation.

```bash
mtbls submission check-folders \
  --study-id MTBLSxxx \
  --metadata-files-path ./MTBLSxxx \
  --data-files-path ./MTBLSxxx/FILES
```

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--study-id` | No | Option | Validate sample, assay, and MAF filenames against this accession. |
| `-p`, `--metadata-files-path`, `--metadata-path` | No | Option | Local ISA-Tab metadata directory. Defaults to the current directory. |
| `--data-files-path`, `--data-files-root-path` | No | Option | Local data `FILES` directory. Defaults to `<metadata-files-path>/FILES`. |
| `-o`, `--output` | No | Option | Override the folder check report JSON path. Without this option, the report is saved under the local submission cache folder. |

The report includes errors and warnings for metadata filename issues, missing required local metadata files, metadata/data file references, accepted data folder structure, compressed raw data folder requirements, and related file/folder standards. It prints a JSON report, saves it as `~/metabolights_data/submission/cache/folder_check_report.json` by default, lets you override the path with `-o` or `--output`, and exits with status code `1` when errors are found. The accession is optional; without it the command runs structural and reference checks, while `--study-id` additionally validates sample, assay, and MAF filenames.

Example submission folders are available under `examples/submission`. Use the valid folder to try a complete minimal study, or use the `invalid-*` folders to test validation and error handling scenarios.

To try the valid example as-is:

```bash
mtbls submission check-folders \
  --study-id MTBLSXXX \
  --metadata-files-path examples/submission/valid/MTBLSXXX \
  --data-files-path examples/submission/valid/MTBLSXXX/FILES \
  -o folder_check_report.json
```

To adapt the example for a real provisional study:

1. Copy `examples/submission/valid/MTBLSXXX` to your working folder.
2. Rename the copied study folder from `MTBLSXXX` to your assigned study ID, for example `MTBLSxxx` or `REQxxx`.
3. Rename study-specific files so they use the same study ID: `s_<study_id>.txt`, `a_<study_id>_lc-ms.txt`, and `m_<study_id>.tsv`.
4. Update the same study ID inside `i_Investigation.txt`, the assay file reference in `i_Investigation.txt`, and the metabolite assignment file references in the assay file.
5. Replace the example sample, assay, MAF, and data-file content with your own values.
6. Run `mtbls submission check-folders` before uploading metadata or data.

### 8. Validation

#### `mtbls submission validate STUDY_ID`

Run local validation by default, or remote validation with `--remote-validation`.

Local validation:

```bash
mtbls submission validate MTBLSxxx \
  -p ./MTBLSxxx \
  --data-files-root-path ./MTBLSxxx/FILES \
  -o local_validation_report.json
```

Remote validation:

```bash
mtbls submission validate MTBLSxxx --remote-validation --sync-data-files -o remote_validation_report.json
```

Both local and remote report JSON files include top-level `errorCount` and `warningCount` fields. The repeated validation `summary` section is omitted, while the detailed violations remain available for diagnosis.

| Name | Required | Kind | Purpose |
| --- | --- | --- | --- |
| `--jwt-token` | No | Option | Existing JWT to import or use with `--stateless`. |
| `--stateless` | No | Flag | Use the JWT directly. Requires `--jwt-token` and `--remote-validation`. |
| `STUDY_ID` | Yes | Argument | Study accession. |
| `--default-submission-data-path` | No | Option | Parent folder for default local metadata lookup. |
| `-p`, `--metadata-files-path`, `--metadata-path` | No | Option | Local ISA-Tab metadata directory. |
| `--data-files-root-path` | Local only | Option | Local data root for local validation. Not required for `--remote-validation`. |
| `--remote-validation` | No | Flag | Run validation through the remote submission API. |
| `--sync-data-files` | Remote only | Flag | Index private FTP data files and wait for completion before validation. |
| `--mtbls-validation-wasm-path` | No | Option | Local standalone WASM or OPA WASM validation bundle path. |
| `--mtbls-validation-wasm-url` | No | Option | URL to download validation WASM when missing. |
| `--mtbls-validation-endpoint` | No | Option | Validation API endpoint for remote validation. |
| `--mtbls-submission-endpoint` | No | Option | Submission API endpoint for remote validation. |
| `--validation-bundle-path`, `--mtbls-validation-bundle-path` | No | Option | Local OPA validation bundle path. |
| `--validation-bundle-url`, `--mtbls-validation-bundle-url` | No | Option | URL to download the OPA validation bundle. |
| `--refetch-validation-bundle` | No | Flag | Download the bundle even if the local file exists. |
| `--opa-executable-path` | No | Option | OPA executable path. Default: `opa`. |
| `--validation-input-path` | No | Option | Save generated local validation input JSON. |
| `--config-file` | No | Option | Validation override configuration file. |
| `--overridden-rules-file-path` | No | Option | Text file of rule IDs or metadata filenames to ignore. |
| `--max-polls` | Remote only | Option | Maximum remote validation status checks. |
| `--poll-interval` | Remote only | Option | Seconds between remote validation polls. |
| `-o`, `-v`, `--output`, `--validation-file-path`, `--validation_file_path` | No | Option | Save validation report JSON. |
| `--output-format` | No | Option | Output format. Currently `json`. |
