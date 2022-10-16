instead of running in the virtual machine, **you can run on the container which installed in the server**
For example
```
name: Container
on: push

jobs:
 node-docker:
  runs-on: ubuntu-latest
  container:
   image: node:13.5.0-alpine3.10
  steps:
   - name: log node version
     run: |
       node -v
       cat /etc/os-release
```
>   container:
   image: node:13.5.0-alpine3.10

This is because the container require an object image

**steps** run in the **container installed in the virtual machine**

**cat** will print the operation system

**Note**: **using a container can take more time than using the steps directly in the virtual machine** ??? 

<img width="1195" alt="image" src="https://user-images.githubusercontent.com/43400649/196023702-424fc0a8-ff9e-4b8c-9f02-dbd50a8b8180.png">


You can use a **specific container** for **a specific step**. So you can run **multiple containers** in steps