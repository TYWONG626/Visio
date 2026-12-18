# Visio-Modifier

Two Python files sit in this folder. Use them before the server, when the drawings or the switch output are not ready yet.

The server itself is in `server-run`. Open `server-run\README.md` for the commands that start the webpage and prepare the input files.


## Long switch commands in the JSON

`JSON_Filter.py` slices long command output taken from a switch. One-line text longer than the limit is split into shorter pieces. Short output is left as it is.

Open PowerShell in this folder and run:

```powershell
python JSON_Filter.py collection.json -o out.json
python JSON_Filter.py collection.json --command "display lldp neighbor"
```

`collection.json` is the switch capture. `out.json` is the sliced file. `--command` keeps one command, for example `display lldp neighbor`.
