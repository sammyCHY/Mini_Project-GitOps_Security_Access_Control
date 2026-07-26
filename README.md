# Mini Project GitOps Security Access Control.


## Module 4: Security and Access Control in ArgoCD

### Lesson 4.1: Implementing role-Based Access Control (RBAC) in ArgoCD.

1. RBAC Overview:

 **Role-Based Access Control (RBAC) in ArgoCD:**

 In ArgoCD, RBAC is a security concept that controls access to resources based on roles assigned to users or service accounts. RBAC ensures that only authorized individuals or components can perform actions within ArgoCD.

**Roles in ArgoCD:**

 - **Admin Role:** This role typically has full control over ArgoCD, including the ability to create, update, and delete applications, manage configurations, and grant/revoke access to other users.

 - **Developer Role:** Developers may have restricted access compared to admins, often limited to managing applications and deploying changes but not modifying global configurations.


 - Viewer Role: Viewers usually have read-only access, allowing them to observe the state of applications and configurations without making any changes.

***********************************************************
### The project prerequisite

- A cluster must be deployed

```
eksctl create cluster \
  --name argocd-cluster \
  --region us-east-1 \
  --version 1.34 \
  --nodes 2 \
  --node-type t3.medium \
  --managed
```

![The Image shows the deployment of eks-cluster](image/eksctl-create-cluster.png)

I have to create a namespace `argocd`

![The Image shows the creation of argocd namespace](image/kubectl-get-ns-argocd.png)

- ArgoCD deployed and running.

The Command below can be used to deploy argocd in eks-cluster after creating a cluster namespace `argocd`.

```
kubectl apply --server-side \
-n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml 
```

![The Image here shows the deployment of argocd in eks-cluster](image/kubectl-get-pod-ns-argocd.png)

********************************************************

 2. Create RBAC Configuration:

    Creating `argocd-rbac.yaml`:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-cluster-admin
  namespace: argocd
subjects:
  - kind: ServiceAccount
    name: argocd-server
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

**Explanation:**

   - `apiversion`: Specifies the API version for RBAC in Kubernetes.

   - `Kind` Defines the type of resource, which is a `RoleBinding` in this case.

   - `metadata`: Contains information about the `RoleBinding`, such as its name and namespace.

   - `subjects`: Identifies the entity (in this case, a ServiceAccount named `argocd-server`) to which the role is being bound.

   - `roleRef`: Specifies the role being referenced, which is `cluster-admin` in this example.


3. Apply RBAC Configuration:

Applying the Configuration:

```
kubectl apply -f argocd-rbac.yaml
```

**Explanation:**

   - `kubectl apply`: Applies the configuration in the specified file to the Kubernetes cluster.

- `-f argocd-rbac.yaml`: Specifies the file containing the RBAC configuration.

![The Image shows the application of argocd rbac in kubernetes](image/argocd-rbac-applied.png)


This command informs Kubernetes to create the specified `RoleBinding` based on the configuration defined in `argocd-rbac.yaml`.

  4. Verify RBAC Configuration:

    Checking the Configuration:

```
kubectl get rolebinding -n argocd
```

![The Image shows the resources rolebinding in argocd ns](image/rolebinding-argocd-deployment.png)

Explanation:

   - `kubectl get rolebinding`: Retrieves information about the role bindings in the specified namespace.

   - `-n argocd`: Specifies the namespace (`argocd` in this case).

This command checks whether the `argocd-cluster-admin` role binding has been successfully created in the `argocd` namespace. If successful, you should see details of the rile binding, confirming that RBAC has been configured.


**Lesson 4.2: Securing ArgoCD with Authentication Strategies (OAuth, SSO)**

1. **OAuth Configuration:**

**OAuth Overview:**

OAuth (Open Authorization) is a security framework that allows third-party applications to obtain limited access to a user's resources without exposing credentials. In ArgoCD, OAuth can be configured to authenticate users and grant them access based on external identity providers.


## Creating `argocd-oauth.yaml`:

```
apiVersion: argoproj.io/v1alpha1
kind: ArgoCD
metadata:
  name: argocd
spec:
  server:
    route:
      hosts:
        - argocd.example.com
    tls:
      insecureEdgeTerminationPolicy: Redirect
  dex:
    config:
      connectors:
        - type: "oidc"
          id: "oauth"
          name: "OAuth"
          config:
            issuer: "https://accounts.google.com"
            clientID: "<YOUR_GOOGLE_CLIENT_ID>"
            clientSecret: "<YOUR_GOOGLE_CLIENT_SECRET>"
            redirectURI: "https://argocd.example.com/auth/callback"
```


I will write extensively and showcase the process to create OAuth then, create ClientID and Client-Secret in the google cloud.

### Follow the step below to create it.

Step 1: Go to Google Cloud Console

Open:

[Click here to access the google cloud](https://console.cloud.google.com/()

Sign in with your Google account.
 
If you already have a project, you can use it.

Otherwise:

- Click the Project drop-down at the top.
- Click New Project.
- Enter a project name, for example:
- ArgoCD-OAuth
- Click Create.
- Wait for the project to be created.
- Select the new project.

Step 2: Click "OAuth consent screen"

Select OAuth consent screen.

If this is the first time you're configuring OAuth for the project, Google will guide you through creating the consent screen.

Step 3: Choose the User Type

You'll be asked to choose:

External ✅ (recommended for personal projects, tutorials, and testing)
Internal (only available if you're using a Google Workspace organization)

Since you're using this for your own ArgoCD project, choose:

External

Then click Create or Get Started (depending on the interface you see).

If you don't see "OAuth consent screen"

Google has updated the interface for some accounts. In that case:

Click APIs & Services.
Click Credentials.
Click + CREATE CREDENTIALS.
Choose OAuth client ID.

If the consent screen hasn't been configured yet, Google will automatically redirect you to set it up before letting you create the OAuth Client ID.


### After the processes above.

One more important thing about your lesson

Your course says:

Create argocd-oauth.yaml and apply it.

Because you're using the standard ArgoCD installation, you've already achieved the same goal by editing argocd-cm and argocd-secret.

So even though your steps differ slightly from the lesson, you are implementing the OAuth configuration in the correct way for your installation.

![The Image here are for the configuration procedure to actualize the configuration ](image/configmap-argocd-edited.png)

![The Image here are for the configuration procedure to actualize the configuration ](image/secret-patched.png)

![The Image here are for the configuration procedure to actualize the configuration ](image/rollout-restarting-server.png)

![The Image here are for the configuration procedure to actualize the configuration ](image/pods-running.png)

**Explanation:**

  - `apiVersion`: Specifies the API version for ArgoCD.

  - `kind`: Defines the type of resource, which is an `ArgoCD` custom resource.

    - `metadata`: Contains information about the ArgoCD instance, such as its name,

    - `spec`: Specifies the configuration for the ArgoCD instance.

    - `server`: Configures the ArgoCD server settings.

    - `route`: Defines the hostname for accessing ArgoCD.

    - `tls`: Configures TLS settings for secure communication. 

    - `dex`: Specifies the Dex configuration for identity services.

    - `connectors`: Describes the identity providers, with the example using OpenID Connect (OIDC) for OAuth.

    - `issuer`: Identifies the URL of the OAuth provider (Google in this case).

    - `clientID` and `clientSecret`: Credentials obtained when registering ArgoCD with the OAuth provider.

    - `redirectURI`: The URI where the OAuth provider redirects after successful authentication.


2. Apply OAuth Configuration:
Applying the Configuration:

```
kubectl apply -f argocd-oauth.yaml
```

**Explanation:**

- `kubectl apply`: Applies the configuration in the specified file to the kubernetes cluster.

- `-f argocd-oauth.yaml`: Specifies the file containing the OAuth configuration.


This command applies the OAuth configuration to your ArgoCD instance, enabling OAuth-based authentication.


3. Verify OAUth Configuration:

    Verifying OAuth Authentication:

After applying the configuration, access the ArgoCD UI (`https://argocd.example.com`) and try logging in using OAuth. If successful, it indicates that the OAuth authentication is working as expected.

4. Single Sign-On (SSO) Configuration:

SSO Overview:

Single Sign-On (SSO) allows users to log in once and access multiple application without re-authenticating. In ArgoCD, SSO can be configured to integrate with an SSO provider, enhancing user experience and security.

Login into the argocd but first decode the login secret with this command.

```
$ kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 --decode
GAdPf-zzjMvrTltt
```

**Configuring SSO with Preferred Provider:**

Follow the ArgoCD documentation for [SSO Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/sso/) to configure ArgoCD with your preferred SSO provider.


This documentation will guide you through the steps of integrating ArgoCD with your chosen SSO provider, ensuring seamless authentication across multiple applications.

In summary, these steps help secure ArgoCD by implementing OAuth for authentication and providing options for Single Sign-On integration, Enhancing both security and user convenience.


**Lesson 4.3: Audit Trails and Compliance Strategies in ArgoCD**

**Objective:** Implement audit trails and compliance strategies to track changes in ArgoCD.

1.  Audit Logs Configuration:


    - Go to the ArgoCD documentation for [Audit Logs Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/audit/)

    - Configure audit logs by updating the ArgoCD configuration:

```
apiVersion: argoproj.io/v1alpha1
kind: ArgoCD
metadata:
  name: argocd
spec:
  server:
    config:
      url: https://argocd.example.com
      'logFormat': "text"
```

2.  **Compliance Strategies**

    - Discuss strategies for compliance, such as regular audits, version control of ArgoCD configurations, and integration with compliance tools.

3.  **Verification:**

    - Verify that audit logs are being generated by checking the logs of the ArgoCD server pod:

```
kubectl logs -n argocd <argocd-server-pod-name>
```

  - Look for audit log entries indicating changes made in ArgoCD. 

