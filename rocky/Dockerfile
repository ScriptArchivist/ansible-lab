FROM rockylinux:9

RUN dnf install -y \
        openssh-server \
        python3 \
        sudo && \
    dnf clean all

RUN ssh-keygen -A

RUN useradd -m -s /bin/bash ansible && \
    echo "ansible:ansible" | chpasswd && \
    usermod -aG wheel ansible && \
    echo "ansible ALL=(ALL) ALL" > /etc/sudoers.d/ansible && \
    chmod 440 /etc/sudoers.d/ansible

RUN mkdir -p /run/sshd

RUN mkdir -p /home/ansible/.ssh

COPY keys/authorized_keys /home/ansible/.ssh/authorized_keys
COPY rocky/sshd_config /etc/ssh/sshd_config

RUN chown -R ansible:ansible /home/ansible/.ssh && \
    chmod 700 /home/ansible/.ssh && \
    chmod 600 /home/ansible/.ssh/authorized_keys

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]