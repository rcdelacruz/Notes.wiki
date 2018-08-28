Issue:
How can I run pods as root in a custom security context constraints (scc)?

Resolution:
The scc should have the following entries:

```
# oc edit scc myscc or oc edit scc anyuid 

[...]
allowPrivilegedContainer:  true
[...]
runAsUser:
  type: RunAsAny
[...]
```
Create a new service account named my-service-account

```
#  oc create serviceaccount my-service-account
```
Grant access to the scc and your service account:

```
# oc adm policy add-scc-to-user myscc -z my-service-account
```
Edit your deployment config accordingly:

```
# oc edit dc myapp
```
Add under the spec.containers section:

```
 spec:
      containers:
      - image: xxxxx/myproject/myapp:latest
        imagePullPolicy: Always
        name: myapp
        resources: {}
        securityContext:   <-- Add
          privileged: true  <---- this
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      securityContext: 
        runAsUser: 0     <-- Add
      serviceAccount: my-service-account <-- Add
      serviceAccountName: my-service-account   <--- this
      terminationGracePeriodSeconds: 30
```