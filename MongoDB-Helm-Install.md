`helm repo add bitnami https://charts.bitnami.com/bitnami`

`helm install tournamentdb bitnami/mongodb --set podSecurityContext.fsGroup=1000570000,containerSecurityContext.runAsUser=1000570000,auth.enabled=false`