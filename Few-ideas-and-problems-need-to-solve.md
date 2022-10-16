https://github.com/orgs/community/discussions/25792
Is it possible to checkout code before starting a service? #25792

1. The question and answer above is for a known issue when using github actions service container e.g. wiremock service cannot mount the entire repository/wiremock-service folder/__files or mapping. The only thing it could do is the calling curl command to mount 1 single mock file which is not the acceptance 

2. What you can do is about create a docker service and host in docker, then download it while the job is running 

https://www.udemy.com/course/github-actions/learn/lecture/17590122#overview

3. build the dockerfile, make sure the homedirectory is correct
https://github.com/wiremock/wiremock-docker/blob/2.34.0/Dockerfile
Then use docker compose to build it become a container, then run on github action
4. 
https://stackoverflow.com/questions/70961765/docker-container-with-wiremock-could-not-find-stub-mappings


5. check the docker-compose file if correct home /home/wiremock/__files

volumes:
      - ./src/wiremock-service/__files:/home/wiremock/__files
      - ./src/wiremock-service/mapping:/home/wiremock/mappings
