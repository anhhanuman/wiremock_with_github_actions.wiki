https://github.com/orgs/community/discussions/25792
Is it possible to checkout code before starting a service? #25792

This is a problem when using github actions service container e.g. wiremock service which cannot mount the entire repository/wiremock-service folder/__files or mapping. The only thing it could do is the calling curl command to mount 1 single mock file which is not the acceptance 

2. What you can do is about create a docker service and host in docker, then download it while the job is running 

3. build the dockerfile, make sure the homedirectory is correct
https://github.com/wiremock/wiremock-docker/blob/2.34.0/Dockerfile
Then use docker compose to build it become a container, then run on github action
