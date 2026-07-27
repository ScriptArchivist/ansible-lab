FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && \
    apt install -y \
        openssh-server \
        python3 \
        sudo && \
    apt clean

RUN useradd -m -s /bin/bash ansible && \
    echo "ansible:ansible" | chpasswd && \
    usermod -aG sudo ansible && \
    echo "ansible ALL=(ALL) ALL" >/etc/sudoers.d/ansible

RUN mkdir /var/run/sshd

RUN mkdir -p /home/ansible/.ssh

COPY keys/authorized_keys /home/ansible/.ssh/authorized_keys
COPY ubuntu/sshd_config /etc/ssh/sshd_config

RUN chown -R ansible:ansible /home/ansible/.ssh && \
    chmod 700 /home/ansible/.ssh && \
    chmod 600 /home/ansible/.ssh/authorized_keys

EXPOSE 22

CMD ["/usr/sbin/sshd","-D"]