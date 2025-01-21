# With docker

* Go to your cyberbro directory (e.g. `/opt/cyberbro`).
* `docker compose down`
* `git pull`
* `docker compose up --build `
> [!WARNING]
> Be careful that your `secrets.json` is up to date

# Without docker

* Go to your cyberbro directory (e.g. `/opt/cyberbro`).
* `git pull`
* `pip install -r requirements.txt`
* `gunicorn -w 4 -t 4 -b 0.0.0.0:5000 app:app` (or using `supervisord.conf`)
> [!WARNING]
> Be careful that your `secrets.json` is up to date
