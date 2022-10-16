instead of running in the virtual machine, **you can run on the container which installed in the server**
For example

Name: Container
on: push

jobs:
 node-docker:
  runs-on: ubuntu-latest
  container