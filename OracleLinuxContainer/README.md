# Creating docker container to be run as Jenkins agent.
### 1. From a base image.
### 2. Install openssh and openssh server.
### 3. Creating a default group and user for Jenkins user with default HOME directory.
### 4. Generating SSH keys for secure communication.
### 5. COPY JAVA tar from HOST machine to current work directory.
### 6. Unpacking JAVA tarball and configuring JAVA_HOME env variable.
### 7. Create a SSHD directory and execute the SSHD binary.
