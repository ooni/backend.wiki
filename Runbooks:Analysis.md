### Analysis runbook

The Analysis tool runs a number of threads to monitor the slow query summary and more.
See https://github.com/ooni/pipeline/blob/master/af/analysis/analysis/analysis.py

#### Manual deployment

```
ssh fastpath.ooni.nu
sudo apt-get update
apt-cache show analysis | grep Ver | head -n5
sudo apt-get install analysis
```

#### Restart
`sudo systemctl restart analysis`

#### Log monitoring

```
sudo journalctl -f -u analysis
```

#### Monitoring dashboard

https://mon.ooni.nu/grafana/d/0NwR3eUWz/fastpath?orgId=1&from=now-7d&to=now