# Gitlab + Kubernetes Integration
```
1. Create a new project via Openshift CLI or console
2. Create the token

As normal user create a token for the project

oc create serviceaccount gitlab-runner-mysvcacct -n myproject
oc describe serviceaccount gitlab-runner-mysvacct -n myproject
oc describe secret gitlab-runner-service-token-5qj6q


3. grant the edit role to the service account
oc adm policy add-role-to-user edit system:serviceaccount:nodejs-example:gitlab-runner-service

4. In gitlab go to project > settings > Integrations > Kubernetes

Kubernetes namespace: your openshift project
API URL: https://paas.lan.terhaak.de:8443
Service token: the token from above
Custom CA bundle: the CA openshit uses

The data for the custom CA can be found in the file /etc/origin/master/ca-bundle.crt on the openshift master server.
```
