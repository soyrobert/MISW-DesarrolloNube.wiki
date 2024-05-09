Codigo para crear templates de instancias en google cloud a partir de instancias ya creadas, por ejemplo para el backend api de nuestro proyecto:

```bash
gcloud compute instance-templates create vm-backend-api-template-v3 \
    --source-instance=vm-backend-api \
    --source-instance-zone=us-central1-f \
    --region=us-central1

