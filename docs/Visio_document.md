# AP catalog vs Visio

One server PC compares Cisco DNAC, Huawei NCE, and LLDP with Visio drawings, then writes the text you select. Phase 1 (steps 01–03) only reports differences. Phase 2 (steps 04–05) edits drawings.

Clients call `http://<pc-name>:8000/route/...`. `<pc-name>` is the name printed in the server window when uvicorn starts (`Other PCs: http://...`). `GET /docs` redirects to `/route/docs`. Do not put the Wi-Fi address in the URL. Both PCs must be on the same network.

Every call except `GET /route` sends header `X-API-Key`.

This product is built around the drawing styles already in the current site set. It is not a general-purpose Visio parser. Read [Limits](#limits) before you trust a new site or a non-standard page.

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

On the docs page: **Authorize** → paste the key → **Try it out** → fill the form → **Execute**. Copy `job_id` from the 202 body. Poll progress until `status` is `done`, then download. Open the 03 workbook and check a few APs before you call apply-edits.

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

| Client step | Command or action |
|-------------|-------------------|
| 1. Drop the four sources | Files under `client\inputs` |
| 2. Convert `.vsd` | `python convert_vsd_to_vsdx.py --folder "…" --overwrite` from `server-run\server` |
| 3. Date and glue exports | `python prepare_inputs.py` from `server-run\client` |
| 4. Open the API page | `http://<pc-name>:8000/route/docs` → Authorize → upload |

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

In the 03 workbook, check at least: the AP name, the Visio IP, the Visio port, and the story or bucket column. If those look wrong for a site, do not apply edits for that site until you understand why.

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

4. Open the `Other PCs` URL, authorize, and upload `visio.zip` plus the three dated Excel files from `inputs\by_date`.

Optional script path (server already running):

```powershell
pip install requests
python call_api.py --address http://<pc-name>:8000 --key YOUR_KEY
```

Do not print the API key into a shared log. Prefer the docs page when you want to pick files by hand.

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

Large drawing sets take a long time on steps 02a, 03, and 04. A quiet log with one AP name still on screen usually means work continues, not a deadlock. Wait for `status` = `done`.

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

Use `site` when only one campus looks correct in the 03 workbook. Use `exclude` when one campus still needs a person. Blank `categories` writes name, IP, port, and path separators for the sites you allow.

## Steps

| Step | Result |
|------|--------|
| 01 | Catalog row per AP from the three exports |
| 02a | Visio name, interface port, and IP |
| 02b | Cisco or Huawei from the drawing legend |
| 03 | Catalog row paired to a Visio row. This is the file you read |
| 04 | Copies the drawings, then writes the categories you chose |
| 05 | Each AP is finished, or still needs a person |

01–03 show how DNAC, NCE, and LLDP differ from Visio. 04–05 write only what you select after that review.

![Steps](logic_charts/03_steps.png)

## Keep and delete

Blank `keep_for` keeps the temp files until you delete them. `DELETE /route/jobs/{compare_job_id}` removes those files. Deleting only the apply `job_id` forgets that job and leaves the files, because the compare job owns the folder. A running job is not removed by the keep-for clock.

## Limits

Treat the compare as a strong helper for drawings that look like the current set. It is not perfect. A wrong Visio read can put the wrong IP or port on an AP, and phase 2 will write that wrong text if you apply without checking the 03 workbook.

### Network and files

| Limit | What happens |
|-------|----------------|
| Different network or wrong URL | Client cannot reach `/route/docs`. Use the PC name from the server window, not the Wi-Fi address |
| Raw LLDP JSON on the docs page | Upload fails or the neighbors sheet is empty. Run `prepare_inputs.py` first |
| Several `Visio D-M-YYYY` folders in one zip | Only the newest date is read |
| Paths named old, archive, backup, decom, discom | Those drawings are skipped on purpose |
| Restart uvicorn | Old `job_id` values return 404. Jobs live only in that process |

### File format

| Limit | What happens |
|-------|----------------|
| `.vsd` left as `.vsd` | Text can still be read. Blank AP icons are often missed, so a "missing AP icon" note can be false |
| Converted `.vsdx` | Same pages and text as the current set expect. Convert before you zip |
| Incomplete Aspose convert (no license) | Drawing can look empty. Use a real license or Visio COM |

### Drawing style (cover yourself)

The reader looks for AP name, IP, and switch port close together: in one vertical stack, inside one box, or in one column under the AP. Connector arrows that stay near that stack are part of the current set.

| Situation | Risk |
|-----------|------|
| New site Visio whose layout is not like any campus already in the set | Name, IP, or port may attach to the wrong AP, or an AP may stay unpaired |
| Messy page: AP name on the left, IP and port on the far right, joined only by long arrows across empty space | Port or IP can glue to a different AP than the name |
| Labels in a table, a legend block, or a callout far from the icon | Those texts may be ignored or paired to the nearest wrong shape |
| Several APs share one box and leftover ports are ordered only by position | Order can disagree with how a person would read the page |
| "decom" or "old" written as freehand text on the page (not in the file or tab name) | The AP is still read. Retirement uses folder, file, and page-tab names |

![When a drawing may mismatch](logic_charts/04_drawing_limits.png)

**Before you apply edits on a new or messy site:** download phase 1, open `03_Catalog_vs_Visio_Compare.xlsx`, and spot-check that site. If pairs look wrong, use `site` / `exclude` on apply-edits, or fix the drawing layout and run compare again. Do not treat a green or "finished" line in step 05 as proof that every new-style page was read correctly.

### Pairing and apply

| Limit | What happens |
|-------|----------------|
| Catalog and Visio disagree on name, IP, or port | 03 reports the difference. You choose what to write in phase 2 |
| Soft pairing left on (default) | Extra candidates can still pass. Read the story column |
| Soft pairing off | Fewer pairs. Some true matches may drop |
| Blank `categories` on apply | Writes name, IP, port, and path separators for the sites you allow |
| Path separators only (`_` vs `-`) | Treated as the same AP name when the rest matches |

The program handles the problems already seen in the current Visio set. An entire new site whose drawing method has no similar style in that set can mismatch. Check 03 before you write.
