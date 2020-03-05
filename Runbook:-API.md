# How to deploy a new API version

* Build a new ooni/api docker image

From inside `ooni/api` run:
```
ooni/sysadmin/scripts/docker-build
```

It will build a docker image and upload it to docker hub.

* From inside `ooni/sysadmin` edit `oomsm_tag` inside of `ansible/roles/ooni-measurements/vars/main.yml` (https://github.com/ooni/sysadmin/blob/master/ansible/roles/ooni-measurements/vars/main.yml#L3) with the version of the docker image

* Commit this change and push to `ooni/sysadmin`

* Run from inside `ooni/sysadmin/ansible`: `./play deploy-api.yml -t api`

* Connect to https://api.ooni.io/api/v1/measurements and check that everything works