# Jenkins Learning Path
##	1. Creating docker container to be run as Jenkins agent.
####		a. Download JAVA on host machine.
			<code>wget https://download.oracle.com/java/17/archive/jdk-17.0.3_linux-x64_bin.tar.gz</code>
####		b. Make sure JAVA tar is located in the same directory as Dockerfile.
			<code>ls -l</code>
			
####		c. Run docker build command.
			<code>docker build -t \<tag name\> . </code>
