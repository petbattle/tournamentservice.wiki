`helm repo add bitnami https://charts.bitnami.com/bitnami`

`helm install tournamentdb bitnami/mongodb --set podSecurityContext.fsGroup=1000580000,containerSecurityContext.runAsUser=1000580000,auth.enabled=true,auth.password=tpassword,auth.username=tuser,auth.database=tauth`