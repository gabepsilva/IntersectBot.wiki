# How it works
### Build
1. Each commit to any branch, except **Deployment**, with trigger  [image-builder.cloudbuild.yaml](https://github.com/gabrielpsilva/IntersectBot/blob/master/image-builder.cloudbuild.yaml) in Google Cloud Build.

2. The Build process automatically stores the Docker image in Google Container Register

[Deployment log example](https://github.com/gabrielpsilva/IntersectBot/wiki/Deployment-log-example)

### Deployment

3. Each commit to **Deployment branch** will trigger [dev-deployment.cloudbuild.yaml](https://github.com/gabrielpsilva/IntersectBot/blob/master/image-builder.cloudbuild.yaml) in Google Cloud Build.

4. Wait a few minutes and check the application

[Deployment log example](https://github.com/gabrielpsilva/IntersectBot/wiki/Deployment-log-example)