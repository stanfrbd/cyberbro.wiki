# Advanced options for secrets.json

## Supervisord options (for docker only)

This options will be applied only if the script `prod/advanced_config.py` is run (automatic in docker)

* Adding `"supervisord_workers_count": 1` in `secrets.json` will set `-w 1` in `supervisord.conf`
* Adding `"supervisord_threads_count": 1` in `secrets.json` will set `-t 1` in `supervisord.conf`

> [!NOTE]
> These variables are optional, so if they don't exist in `secrets.json`, the original config (in `prod/supervisord.conf`) will be applied by default.

## API prefix in `app.py` and `index.html` options

* Adding `"api_prefix": "my_api"` in `secrets.json` will set all the original prefix `/api/` endpoints to be renamed by prefix `/my_api/` endpoints in the files `app.py` and `index.html`

> [!NOTE]
> This variable is optional, so if it doesn't exist in `secrets.json`, the API will be accessible at `/api/` by default.

## Selected engines in the GUI (`index.html` only)

* Adding `"gui_enabled_engines": ["reverse_dns", "rdap"]` in `secrets.json` will restrict usage of these two engines in the GUI.

> [!NOTE]
> This variable is optional, so if it doesn't exist in `secrets.json`, all engines will be displayed in the GUI.

> [!TIP]
> Example: for the demo instance of cyberbro, only these engines are used: 
> `"gui_enabled_engines": ["reverse_dns", "rdap", "ipquery", "abuseipdb", "virustotal", "spur", "google_safe_browsing", "shodan", "phishtank", "threatfox", "urlscan", "google", "github", "opencti", "abusix"]`