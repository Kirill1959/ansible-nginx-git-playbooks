FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y openssh-server sudo python3 systemd systemd-sysv && \
    rm -rf /var/lib/apt/lists/* && \
    useradd --create-home --shell /bin/bash ansible && \
    usermod -aG sudo ansible && \
    mkdir -p /home/ansible/.ssh && \
    ssh-keygen -A && \
    systemctl enable ssh

COPY authorized_keys /home/ansible/.ssh/authorized_keys

RUN chown -R ansible:ansible /home/ansible/.ssh && \
    chmod 700 /home/ansible/.ssh && \
    chmod 600 /home/ansible/.ssh/authorized_keys

STOPSIGNAL SIGRTMIN+3

CMD ["/sbin/init"]
