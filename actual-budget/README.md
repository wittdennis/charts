# actual-budget

![Version: 0.0.0](https://img.shields.io/badge/Version-0.0.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 26.12.0](https://img.shields.io/badge/AppVersion-26.12.0-informational?style=flat-square)

A Helm chart for Actual Budget.
Actual is a local-first personal finance app; this chart runs its sync server, which stores budget files and syncs changes between devices.

## Maintainers

| Name | Email | URL |
| ---- | ------ | --- |
| Dennis Witt |  | <https://github.com/wittdennis> |

## Source Code

* <https://github.com/wittdennis/charts/tree/main/actual-budget>
* <https://github.com/actualbudget/actual>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| extraEnv | list | `[]` | Additional environment variables for the server container, e.g. `[{"name": "ACTUAL_TOKEN_EXPIRATION", "value": "openid-provider"}]`. All options can be found here: https://actualbudget.org/docs/config/ |
| fullnameOverride | string | `""` |  |
| image | object | `{"pullPolicy":"IfNotPresent","registry":"docker.io","repository":"actualbudget/actual-server","tag":""}` | This sets the container image more information can be found here: https://kubernetes.io/docs/concepts/containers/images/ |
| image.pullPolicy | string | `"IfNotPresent"` | This sets the pull policy for images. |
| image.registry | string | `"docker.io"` | Container registry where the repository is hosted |
| image.repository | string | `"actualbudget/actual-server"` | Container repository |
| image.tag | string | `""` | Overrides the image tag whose default is the chart appVersion. |
| imagePullSecrets | list | `[]` | This is for the secretes for pulling an image from a private repository more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/ |
| ingress | object | `{"annotations":{},"className":"","enabled":false,"hosts":[{"host":"chart-example.local","paths":[{"path":"/","pathType":"ImplementationSpecific"}]}],"tls":[]}` | This block is for setting up the ingress for more information can be found here: https://kubernetes.io/docs/concepts/services-networking/ingress/ |
| livenessProbe | object | `{"httpGet":{"path":"/health","port":"http"}}` | This is to setup the liveness and readiness probes more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ |
| login.allowedMethods | list | `["password","header","openid"]` | Login methods the server accepts |
| login.method | string | `"password"` | Login method offered by the server, possible options are: password, header, openid. More information can be found here: https://actualbudget.org/docs/config/#loginmethod |
| nameOverride | string | `""` | This is to override the chart name. |
| nodeSelector | object | `{}` | Selector to control on which node the pods should be running |
| openid | object | `{"authMethod":"openid","clientId":"","discoveryUrl":"","enforce":true,"existingSecret":"","existingSecretKey":"client-secret","providerName":"OpenID Connect","serverHostname":"","userCreationMode":"manual"}` | OpenID Connect settings, applied when login.method is openid. The server stores OpenID in its database on the first start; switching back to another method is done in the Actual settings, not by changing login.method. More information can be found here: https://actualbudget.org/docs/config/oauth-auth/ |
| openid.authMethod | string | `"openid"` | Flow used against the provider, possible options are: openid, oauth2 |
| openid.clientId | string | `""` | Client ID registered at the provider |
| openid.discoveryUrl | string | `""` | Discovery URL of the provider, e.g. `https://auth.example.com/application/o/actual/.well-known/openid-configuration` |
| openid.enforce | bool | `true` | Accept only OpenID logins, regardless of login.allowedMethods |
| openid.existingSecret | string | `""` | Existing secret holding the client secret. It is mounted as a file, never passed as an environment variable |
| openid.existingSecretKey | string | `"client-secret"` | Key of the client secret in openid.existingSecret |
| openid.providerName | string | `"OpenID Connect"` | Name of the provider shown on the login page |
| openid.serverHostname | string | `""` | Public URL of the server. The provider has to allow `<serverHostname>/openid/callback` as redirect URI |
| openid.userCreationMode | string | `"manual"` | How users get created, possible options are: manual (an admin adds them), login (on their first login). The first user to log in always becomes the admin |
| persistence.data | object | `{"accessMode":"ReadWriteOnce","className":null,"enabled":true,"existingVolumeClaim":null,"size":"1Gi"}` | Settings for the data pvc mounted at /data (holds the account database and the budget files) |
| persistence.data.accessMode | string | `"ReadWriteOnce"` | Access mode of the persistent volume claim |
| persistence.data.className | string | `nil` | Storage class to use for persistent storage. If left empty default storage class will be used. |
| persistence.data.enabled | bool | `true` | When false an emptyDir will be provisioned. Use this only for dev purposes |
| persistence.data.existingVolumeClaim | string | `nil` | Use an existing claim instead of creating one |
| persistence.data.size | string | `"1Gi"` | Size for the persistent volume claim. |
| podAnnotations | object | `{}` | This is for setting Kubernetes Annotations to a Pod. For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| podLabels | object | `{}` | This is for setting Kubernetes Labels to a Pod. For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| podSecurityContext | object | `{"fsGroup":1001,"fsGroupChangePolicy":"OnRootMismatch","runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | Security context of the pod. The image runs as root unless told otherwise; 1001 is its `actual` user. More information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ |
| readinessProbe.httpGet.path | string | `"/health"` |  |
| readinessProbe.httpGet.port | string | `"http"` |  |
| resources | object | `{}` |  |
| route | object | `{"additionalRules":[],"annotations":{},"enabled":false,"filters":[],"hostnames":[],"labels":{},"matches":[{"path":{"type":"PathPrefix","value":"/"}}],"parentRefs":[]}` | This block is for setting up gateway api http route. More information can be found here: https://gateway-api.sigs.k8s.io/ |
| route.additionalRules | list | `[]` | Any custom rule you want to specify |
| route.annotations | object | `{}` | Additional annotations for the HTTPRoute |
| route.enabled | bool | `false` | Flag to control if route should be created |
| route.filters | list | `[]` | Filter that should be added to the default rule |
| route.hostnames | list | `[]` | Hostnames of the HTTPRoute |
| route.labels | object | `{}` | Additional labels for the HTTPRoute |
| route.matches | list | `[{"path":{"type":"PathPrefix","value":"/"}}]` | Matches for the default rule |
| route.parentRefs | list | `[]` | Gateway reference that the HTTPRoute should bind against |
| securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"privileged":false,"readOnlyRootFilesystem":true,"runAsNonRoot":true}` | Security context of the server container |
| service | object | `{"port":80,"type":"ClusterIP"}` | This is for setting up a service more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/ |
| service.port | int | `80` | This sets the ports more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports |
| service.type | string | `"ClusterIP"` | This sets the service type more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types |
| serviceAccount | object | `{"annotations":{},"automount":false,"create":true,"name":""}` | This section builds out the service account more information can be found here: https://kubernetes.io/docs/concepts/security/service-accounts/ |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.automount | bool | `false` | Automatically mount a ServiceAccount's API credentials? |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template |
| tolerations | list | `[]` |  |
| volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition. |
| volumes | list | `[]` | Additional volumes on the output Deployment definition. |
