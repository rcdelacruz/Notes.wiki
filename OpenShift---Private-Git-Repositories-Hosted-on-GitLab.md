1. reuse the `repo-at-gitlab.pub` key

To register the repository SSH key with your private repository on GitLab, go to the Settings for the repository and find the Repository settings page.

On GitLab the repository SSH key is referred to by the term Deploy Key. Search down the Repository settings page and find the Deploy Keys section and expand it. In this section, give the key a name and paste in the contents of the public key file from the SSH key pair. This is the file with the .pub extension, which in our case is called repo-at-gitlab.pub.

Ensure that the Write access allowed checkbox is not enabled. That is, you do not want to grant any user of this repository SSH key write access to the repository, read-only access is sufficient.



2. The next step is to create a secret in OpenShift to hold the private key of the SSH key pair. We showed how to do this using both the web console and command line in prior posts. When using the command line, this was done by creating the secret: 
```
$ oc secrets new-sshauth repo-at-gitlab --ssh-privatekey=repo-at-gitlab
```
3. and enabling access to the secret from the builder service account:
```
$ oc secrets link builder repo-at-gitlab
```

4. To ensure that OpenShift knows the secret is for our private Git repository, we annotate the secret with the complete SSH form of the URI for the repository, including ssh://, dropping any user credentials in the URI in the process.
```
$ oc annotate secret/repo-at-gitlab \
    'build.openshift.io/source-secret-match-uri-1=ssh://gitlab.com/osevg/private-repo.git'
```
