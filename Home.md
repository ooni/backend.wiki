# Handling a stuck pipeline due to slow rsync

It has been quite common recently for the pipeline to get stuck during the rsync process. This can be detected because the `fetcher` task is still running, while the `hist_canning` workflow is marked as failed.

See: https://github.com/ooni/sysadmin/issues/403

In order to fix it you should:

1. Connect to datacollector and `pkill rsync`:

```
ssh datacollector.infra.ooni.io
datacollector:~$ sudo pkill rsync
```

2. Once rsync has been killed check that the task is marked as up-for-retry from the airflow UI and wait for it to conclude.
Tip: sometimes you need to kill rsync a couple of times before it gets a socket which has decent throughput

3. Once it has concluded you can restart the hist_canning DAG. See screenshots below:

![Screenshot 2020-01-14 at 17 04 45](https://user-images.githubusercontent.com/424620/72366864-635dbc00-36fb-11ea-8d5a-32d152613886.png)
![Screenshot 2020-01-14 at 17 04 51](https://user-images.githubusercontent.com/424620/72366863-635dbc00-36fb-11ea-83c2-40d2a8bbb499.png)

![Screenshot 2020-01-14 at 17 04 56](https://user-images.githubusercontent.com/424620/72366861-635dbc00-36fb-11ea-9c39-18dce3e9ad62.png)
![Screenshot 2020-01-14 at 17 05 01](https://user-images.githubusercontent.com/424620/72366860-635dbc00-36fb-11ea-8c84-0735ddc3a9d6.png)

![Screenshot 2020-02-20 at 14 33 39](https://user-images.githubusercontent.com/424620/74938337-1a7ddf00-53ee-11ea-92b2-3168fd8c20b8.png)

