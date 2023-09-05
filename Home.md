# How to Set up Document Generation System

1. Install serverless using ```npm install -g serverless```
2. Add AWS credentials to serverless ```serverless config credentials --provider aws --key <key> --secret <secret>```
3. Add AWS credentials to the sidecar env variables:
```
SIDECAR_ACCESS_KEY_ID=
SIDECAR_SECRET_ACCESS_KEY=
SIDECAR_REGION=eu-west-2
SIDECAR_ARTIFACT_BUCKET_NAME=
SIDECAR_EXECUTION_ROLE=
```
4. Deploy and activate sidecar ```php artisan sidecar:deploy --activate```
5. Deploy serverless instance ```serverless deploy```