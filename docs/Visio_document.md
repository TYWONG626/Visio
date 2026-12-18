# Visio pipeline

One server PC compares Cisco DNAC, Huawei NCE, and LLDP with Visio drawings, then updates text on the drawings you choose.

Client and server must be on the same Wi-Fi. From the client, `ping` the server IP before you call the API.

## Inputs

| Source | You download | Put in `client\inputs` |
|--------|----------------|------------------------|
| DNAC | Device export (CSV or Excel) | File name contains `dnac` or `Devices` |
| NCE | AP export (CSV or Excel) | File name contains `nce` or `deviceinfo` |
| LLDP | Job JSON | File name contains `lldp` |
| Visio | The site drawings | `visio.zip` of `.vsdx` files |

`prepare_inputs.py` turns the LLDP JSON into Excel, attaches switch ports onto the NCE export, and files each source under `inputs\by_date\YYYY-MM-DD\`.

## Outputs

**Phase 1** (`POST /run-to-compare`, steps 01–03) returns five files. No drawing is edited.

| File | Contents |
|------|----------|
| `01_AP_Source_Catalog.xlsx` | One catalog row per AP from DNAC, NCE, and LLDP |
| `02a_Visio_Inventory.xlsx` | AP name, port, and IP read from Visio |
| `02b_Visio_AP_Vendor.xlsx` | Cisco or Huawei hint from the drawing |
| `03_Catalog_vs_Visio_Compare.xlsx` | Catalog vs Visio. This is the file you review |
| `source_manifest.json` | Which export file and which day each source used |

**Phase 2** (`POST /apply-edits`, steps 04–05) adds `04_Visio_Update_Actions.xlsx` and `05_Visio_Followup_Report.xlsx`, plus **only the `.vsdx` files that were edited**. Unchanged drawings stay on the client.

![What you send and what you get back](logic_charts/00_inputs_outputs.png)

## Server PC

One computer hosts the API. In `server-run\server`:

```powershell
pip install -r requirements.txt
python -c "import secrets; print(secrets.token_urlsafe(32))"
$env:API_KEY="paste-the-string-here"
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

Leave that window open. On this PC the page is [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs). Other PCs use `http://<server-ip>:8000/docs`.

![Two PCs, one network](logic_charts/01_setup.png)

## Client PC

1. Copy DNAC, NCE, LLDP, and the Visio files into `server-run\client\inputs`.
2. Convert every `.vsd` to `.vsdx` before you zip the drawings:

```powershell
python convert_vsd_to_vsdx.py --folder "path\to\the drawings" --overwrite
```

Skip this and the reader can miss a blank AP icon. A `.vsd` can still be read. The icon check is not as reliable as on `.vsdx`.

3. In `server-run\client`:

```powershell
python prepare_inputs.py
```

4. Confirm `ping <server-ip>` works.
5. Open `http://<server-ip>:8000/docs`. Click **Authorize** and paste the API key from the server window. Upload `visio.zip` and the dated DNAC, NCE, and LLDP Excel files from `inputs\by_date`.

## API

Header on every call except `GET /`: `X-API-Key`.

![Call order](logic_charts/02_api_calls.png)

### POST /run-to-compare

Steps **01–03**. Shows how DNAC, NCE, and LLDP differ from Visio. Does not edit drawings.

| Field | Body |
|-------|------|
| `visio` | Zip of `.vsdx` drawings |
| `dnac` | DNAC export |
| `nce` | NCE export |
| `lldp` | LLDP neighbors Excel (the file `prepare_inputs.py` wrote, not the raw JSON) |

**202**

```json
{ "job_id": "abc123", "phase": "compare", "status": "running" }
```

### GET /jobs/{job_id}

`running`, `done`, or `failed`.

### GET /jobs/{job_id}/log

Live text. A line that names one AP is progress, not the end of the job. Wait until `status` is `done`.

### GET /jobs/{job_id}/download

Zip of the phase output. **404** until the job is `done`.

### POST /apply-edits

Steps **04–05**. You choose what text to write.

| Field | Body |
|-------|------|
| `compare_job_id` | `job_id` from phase 1 |
| `categories` | Blank = name, IP, port, and path separators. Or `ap_name`, `ap_ip`, `ap_port`, `path_separators` |
| `site` | Optional. Repeat to limit folders |
| `exclude` | Optional. Repeat to skip folders |

**202** returns a new `job_id`. Poll log and download the same way.

## Steps

| Step | Does |
|------|------|
| 01 | Merge DNAC, NCE, and LLDP into one catalog |
| 02a | Read Visio: AP name, interface port, IP |
| 02b | Cisco or Huawei from the drawing legend |
| 03 | Pair catalog rows to Visio rows |
| 04 | Copy drawings, then change the text you selected |
| 05 | Report: finished, or still needs a person |

01–03 are the compare. 04–05 apply the edits you select after you read the 03 workbook.

![Steps](logic_charts/03_steps.png)

## Limits

- Client and server must be on the same Wi-Fi.
- `.vsd` is accepted. Convert to `.vsdx` when you need a reliable AP-icon check.
- Pairing is built for the drawing styles already in this set (name, IP, and port in a stack, box, or column). A page with a different layout can miss a pair.
