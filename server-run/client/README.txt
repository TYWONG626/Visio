Put your own files in inputs. They are not included in this download.

  visio.zip
  a DNAC CSV or Excel whose name contains dnac or Devices
  an NCE CSV or Excel whose name contains nce or deviceinfo
  an LLDP JSON, or the neighbors Excel, whose name contains lldp

Open PowerShell in this folder and run:

  python prepare_inputs.py

Dated copies are written to inputs\by_date. One folder per collection day, with DNAC, NCE, and LLDP inside it. prepare_inputs.py converts an LLDP JSON with the scripts in ..\Server\data.

The docs page can upload the four files without call_api.py. To use the script, the server must already be running. YOUR_KEY is the API_KEY from the window that started the server.

  pip install requests
  python call_api.py --address http://127.0.0.1:8000 --key YOUR_KEY
