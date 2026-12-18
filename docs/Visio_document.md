# AP catalog vs Visio

One server PC compares Cisco DNAC, Huawei NCE, and LLDP with Visio drawings, then writes the text you select. Phase 1 (steps 01–03) only reports differences. Phase 2 (steps 04–05) edits drawings.

Clients call `http://<pc-name>:8000/route/...`. `<pc-name>` is the name printed in the server window when uvicorn starts (`Other PCs: http://...`). `GET /docs` redirects to `/route/docs`. Do not put the Wi-Fi address in the URL. Both PCs must be on the same network.

Every call except `GET /route` sends header `X-API-Key`.

## Resources

| Method | Path | Use |
|--------|------|-----|
| GET | `/route` | Health check. No API key. |
| POST | `/route/run-to-compare` | Start phase 1. Returns `job_id`. |
| GET | `/route/jobs` | List jobs on this server process. |
| GET | `/route/jobs/{job_id}` | Status: `queued`, `running`, `done`, `failed`. |
| GET | `/route/jobs/{job_id}/progress` | Latest step and `done` / `total`. |
| GET | `/route/jobs/{job_id}/log` | Text log. Default last 80 lines. |
| GET | `/route/jobs/{job_id}/download` | Zip. Only when `status` is `done`. |
| POST | `/route/apply-edits` | Start phase 2 from a finished compare job. |
| DELETE | `/route/jobs/{job_id}` | Drop the job. See [Keep and delete](#keep-and-delete). |

![Call order](logic_charts/02_api_calls.png)

On the docs page: **Authorize** → paste the key → **Try it out** → fill the form → **Execute**. Copy `job_id` from the 202 body. Poll progress until `status` is `done`, then download.

| Code | Meaning |
|------|---------|
| 202 | Job accepted. Body has `job_id`. |
| 200 | Status, progress, log, list, or delete. |
| 400 | Bad `categories`, or `keep_for` / `keep_unit` do not match. |
| 401 | Missing or wrong `X-API-Key`. |
| 404 | Unknown `job_id`. |
| 409 | Download before `done`, or apply against a compare job that is missing, still running, or not phase `compare`. |
| 500 | Server was started with no `API_KEY`. |

## Inputs

| Source | Download | Recognized name |
|--------|----------|-----------------|
| DNAC | Device export, CSV or Excel | Starts with `Devices`, or contains `dnac` |
| NCE | AP export, CSV or Excel | Contains `deviceinfo` |
| LLDP | Job JSON | Contains `lldp` or `job` |
| Visio | Site drawings | Zip named `visio.zip`, files inside are `.vsdx` |

Put those four in `server-run\client\inputs` (or `inputs\inbox`). `prepare_inputs.py` converts the LLDP JSON to Excel, glues switch ports onto the NCE export, and writes `inputs\by_date\YYYY-MM-DD\DNAC|NCE|LLDP\`. Upload the dated Excel files, not the raw JSON. The docs page does not convert JSON.

If the zip contains more than one folder named `Visio D-M-YYYY`, only the newest date is read. A zip that is one bundle, or a flat set of site folders, is read as that set. Folder or file names `old`, `archive`, `backup`, `decom`, or `discom` are skipped.

## Outputs

Phase 1 returns five files and does not change a drawing.

| File | What you use it for |
|------|---------------------|
| `01_AP_Source_Catalog.xlsx` | One row per AP from DNAC, NCE, and LLDP |
| `02a_Visio_Inventory.xlsx` | Name, port, and IP read from Visio |
| `02b_Visio_AP_Vendor.xlsx` | Cisco or Huawei taken from the drawing |
| `03_Catalog_vs_Visio_Compare.xlsx` | The review file. Read this before phase 2 |
| `source_manifest.json` | Which file and which day each source used |

Phase 2 adds `04_Visio_Update_Actions.xlsx` and `05_Visio_Followup_Report.xlsx`, plus only the `.vsdx` files step 04 changed. Unchanged drawings stay in your original zip. The server keeps a `Name__OLD_<stamp>.vsdx` backup beside each edit and does not put that backup in the zip.

![What you send and what comes back](logic_charts/00_inputs_outputs.png)

## Server PC

One computer hosts the API. In `server-run\server`:

```powershell
pip install -r requirements.txt
python -c "import secrets; print(secrets.token_urlsafe(32))"
$env:API_KEY="paste-the-string-here"
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

Leave the window open. This PC opens [http://127.0.0.1:8000/route/docs](http://127.0.0.1:8000/route/docs). Copy the `Other PCs` URL from that window for everyone else. The key lives only in that window. Restarting uvicorn clears the in-memory job list; a `job_id` from before the restart returns 404.

![Two PCs](logic_charts/01_setup.png)

## Client PC

1. Copy the DNAC export, NCE export, LLDP JSON, and drawings into `server-run\client\inputs`.
2. Convert `.vsd` to `.vsdx` before you zip. From `server-run\server` (needs the Aspose license next to the script, or Visio installed):

```powershell
python convert_vsd_to_vsdx.py --folder "path\to\the drawings" --overwrite
```

A `.vsd` can still be read. The blank-icon check is not reliable on `.vsd`, so a missing-icon note can be wrong. After conversion, zip the `.vsdx` tree as `visio.zip`.

3. In `server-run\client`:

```powershell
python prepare_inputs.py
```

A second run the same day replaces that day's file. If you drop only one source, the other two stay on their older days and are still used. Mixed days are normal.

4. Open the `Other PCs` URL, authorize, and upload `visio.zip` plus the three dated Excel files.

## POST /route/run-to-compare

Starts steps 01–03. Multipart form.

| Field | Required | Value |
|-------|----------|--------|
| `visio` | Yes | Zip of `.vsdx` |
| `dnac` | Yes | DNAC CSV or Excel |
| `nce` | Yes | NCE CSV or Excel. Prefer the glued file from `prepare_inputs.py` |
| `lldp` | Yes | LLDP neighbors Excel, not the JSON |
| `soft` | No | Blank or `true` (default). `false` turns soft pairing off |
| `allow_mixed` | No | Blank or `true` (default). `false` requires DNAC, NCE, and LLDP on the same day |
| `keep_for` | No | Whole number. Blank keeps server files until DELETE |
| `keep_unit` | With `keep_for` | `days` or `hours`. Not minutes |

**202**

```json
{
  "job_id": "abc123def456",
  "phase": "compare",
  "status": "queued",
  "poll": "/route/jobs/abc123def456",
  "download": "/route/jobs/abc123def456/download"
}
```

Save `job_id`. Phase 2 needs it, and it must be a compare job whose `status` is `done`.

## Watch a job

`GET /route/jobs/{job_id}` returns `status`, `phase`, `error`, `log_lines`, `progress` (last log line), and `progress_event`.

`GET /route/jobs/{job_id}/progress` is the short poll. `progress_event` stays null until the first progress line. It then carries the step name and `done` / `total`. `last_log` can name one AP while later work (accuracy, sheets, Excel save) is still running. `status` stays `running` until the process exits. Download only after `done`.

`GET /route/jobs/{job_id}/log` returns plain text. `tail` defaults to 80. `tail=0` returns the full log.

`GET /route/jobs/{job_id}/download` returns `pipeline_results_{job_id}.zip`. **409** while the job is not `done`.

`GET /route/jobs` lists every job still held by this process.

## POST /route/apply-edits

Starts steps 04–05 on the compare job's files. Form fields.

| Field | Required | Value |
|-------|----------|--------|
| `compare_job_id` | Yes | `job_id` from phase 1 |
| `categories` | No | Blank or `all`: name, IP, port, and path separators. Or a comma list: `ap_name`, `ap_ip`, `ap_port`, `path_separators` |
| `site` | No | Repeat to limit site folders. Empty means every site |
| `exclude` | No | Repeat to skip site folders |
| `soft` | No | Same as phase 1. Blank keeps soft apply on |
| `allow_mixed` | No | Same as phase 1 |
| `keep_for`, `keep_unit` | No | Same rule as phase 1 |

**202** returns a new `job_id` with `phase` `apply` and `parent_job_id` set to the compare job. Poll and download that new id.

**409** if `compare_job_id` is unknown, still running, failed, or not a compare job.

## Steps

| Step | Result |
|------|--------|
| 01 | Catalog row per AP from the three exports |
| 02a | Visio name, interface port, and IP |
| 02b | Cisco or Huawei from the drawing legend |
| 03 | Catalog row paired to a Visio row. This is the file you read |
| 04 | Copies the drawings, then writes the categories you chose |
| 05 | Each AP is finished, or still needs a person |

![Steps](logic_charts/03_steps.png)

## Keep and delete

Blank `keep_for` keeps the temp files until you delete them. `DELETE /route/jobs/{compare_job_id}` removes those files. Deleting only the apply `job_id` forgets that job and leaves the files, because the compare job owns the folder. A running job is not removed by the keep-for clock.

## Limits

- Both PCs on the same network. The client URL is the server PC's name plus `/route`, not the Wi-Fi address.
- Convert `.vsd` to `.vsdx` before the run if you need a reliable AP-icon check.
- Pairing expects the layouts already in this drawing set: name, IP, and port in a stack, a box, or a column. A page with a different layout can miss a pair.
- Several `Visio D-M-YYYY` folders in one zip: only the newest is read. Marked old, archive, backup, decom, and discom paths are skipped.
- The docs page accepts LLDP Excel. JSON conversion stays on the client, in `prepare_inputs.py`.
