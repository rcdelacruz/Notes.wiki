###  Step 1:

CI/CD WORKFLOW
Gitlab Kubernetes integration

1. Create a new project via Openshift CLI or console
2. Create the token

As normal user create a token for the project
```
$ oc -n nodejs-example create serviceaccount gitlab-runner-service

$ oc -n nodejs-example describe serviceaccount gitlab-runner-service

$ oc -n nodejs-example describe secret gitlab-runner-service-token-5qj6q
```
Grant the edit role to the service account

```
$ oc adm policy add-role-to-user edit system:serviceaccount:nodejs-example:gitlab-runner-service
```

In gitlab go to project > settings > Integrations > Kubernetes
```
Kubernetes namespace: your openshift project
API URL: https://paas.lan.terhaak.de:8443
Service token: the token from above
Custom CA bundle: the CA openshit uses
```
The data for the custom CA can be found in the file /etc/origin/master/ca-bundle.crt on the openshift master server.

## Step 2:
Install gitlab-runner on Project using console or CLI

Use the runner-template.yaml

Add policies:
```
$ oc adm policy add-scc-to-user anyuid system:serviceaccount:<project-name>:<application-name>-user

$ oc adm policy add-scc-to-user privileged system:serviceaccount:<project-name>:<application-name>-user
```




***

Login to admin using master ssh: oc login -u system:admin

