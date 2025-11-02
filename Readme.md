# Connection Strings in Kubernetes Test Environment
GeminiCustomerDb=Host=host.docker.internal;Port=5432;Database=geminicustomer;Username=postgres;Password=yourpassword

Create .env file with the above content to set the connection string for GeminiCustomerDb.

## Create Secret in Kubernetes
To create a Kubernetes secret from the .env file, use the following command:
```bash
kubectl create secret generic geminicustomer-secrets --from-env-file .env
```
This command will create a secret named `geminicustomer-secrets` containing the connection string for the GeminiCustomerDb.

