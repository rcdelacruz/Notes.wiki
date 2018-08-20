# Issues
Issue 1:

Service Account cannot get deployment

`error: couldn't get deployment <deployment>: User "system:serviceaccount:<service account>:deployer" cannot get replicationcontrollers in the namespace "<namespace>": User "system:serviceaccount:<service account>:deployer" cannot get replicationcontrollers in project <project> (get replicationcontrollers <deployment>)`

Solution:
```
Add `deployer` serviceaccount to `system:deployer` role
$ oc -n <project> adm policy add-role-to-user -z deployer system:deployer

Add `builder` serviceaccount to `system:image-builder` role
$ oc -n <project> adm policy add-role-to-user -z builder system:image-builder

Add `system:serviceaccounts:<project>` group  to `system:image-puller` role
$ oc -n <project> adm policy add-role-to-group system:image-puller system:serviceaccounts:<project>
```
***

Issue 2:

Unable to login to application behind oauth-proxy

`oauthproxy.go:657: 10.129.0.1:56400 Cookie "_oauth_proxy" not present`


Solution:

```
Add this to existing Configuration files
- '-openshift-review-url=https://openshift.default.svc/apis/authorization.openshift.io/v1/subjectaccessreviews'
- '-redeem-url=https://openshift.default.svc/oauth/token'
- '-validate-url=https://openshift.default.svc/apis/user.openshift.io/v1/users/~'
```


Issue 3:

Unable to delete provisioned services or service accounts

Solution:

```
$ oc edit serviceinstance <service accoutn>  #e.g. localregistry-my-prometheus-apb-h8kvd
```
and find & delete these lines:
```
finalizers:
  - kubernetes-incubator/service-catalog
```

