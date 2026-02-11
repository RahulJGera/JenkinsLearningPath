FROM oraclelinux:8.10
RUN dnf install -y openssh openssh-server vim
RUN groupadd -g 21000 jenkins \
	&& useradd -m -d /home/jenkins -g 21000 -u 1000 -s /bin/bash jenkins
WORKDIR /etc/ssh
RUN ssh-keygen -t rsa -f ssh_host_rsa_key \
	&& ssh-keygen -t ecdsa -f ssh_host_ecdsa_key \
	&& ssh-keygen -t ed25519 -f ssh_host_ed25519_key
WORKDIR /root
COPY ./jdk-17.0.3_linux-x64_bin.tar.gz .
RUN tar -zvxf jdk-17.0.3_linux-x64_bin.tar.gz \
	&& mv -v jdk-17.0.3 /usr/local/ \
	&& rm -rf jdk-17.0.3_linux-x64_bin.tar.gz \
	&& export JAVA_HOME=/usr/local/jdk-17.0.3 \
	&& echo "export JAVA_HOME=/usr/local/jdk-17.0.3" >> .bashrc \
	&& echo "export PATH=$PATH:${JAVA_HOME}/bin" >> .bashrc
RUN mkdir /var/run/sshd
CMD ["/usr/sbin/sshd", "-D"]
