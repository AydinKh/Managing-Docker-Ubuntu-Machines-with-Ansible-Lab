# Lab: Managing Docker Ubuntu Machines with Ansible

In this lab you create two Ubuntu containers (`m1` and `m2`) on Docker, turn them into SSH-reachable "machines", and manage them with **Ansible** running on the host as the **control node**.

## What you will learn

- Creating Ubuntu containers that get their own IP addresses on the Docker bridge network
- Installing and configuring an SSH server inside containers
- Installing Ansible on the host (with `apt` or with `uv`)
- Writing an inventory (`hosts`) and `ansible.cfg`
- Testing connectivity with an ad-hoc command and running a playbook

## Topology

![Network topology: Ansible host, docker0 bridge, containers m1 and m2](images/ansible_docker_topology.svg)

| Machine | Role | IP address |
|---------|------|------------|
| Host | Ansible control node, Docker engine | private IP of the host (e.g. `192.168.1.10`) |
| `docker0` | Docker bridge / gateway | `172.17.0.1` |
| `m1` | Managed node (container) | `172.17.0.2` |
| `m2` | Managed node (container) | `172.17.0.3` |

The containers reach the internet through the host: Docker NATs their traffic, so it leaves with the host's private IP and goes out through your router.

> **Note:** Docker assigns IPs in start order, so `m1` normally gets `172.17.0.2` and `m2` gets `172.17.0.3` when you create them one after the other on a fresh Docker setup. Always confirm with `docker inspect` (Step 5).

## Prerequisites

- A **Linux host** (or WSL2 with Docker Engine installed natively) with Docker installed.
  Docker Desktop on macOS/Windows runs containers inside a VM, so the host cannot reach `172.17.0.x` directly and this lab will not work there as written.
- `sudo` access and an internet connection.

---

## Step 1: Create the containers

```bash
docker run -dit --name m1 ubuntu:24.04
docker run -dit --name m2 ubuntu:24.04
```

`-dit` keeps the containers running in the background. Check them:

```bash
docker ps
```

## Step 2: Install SSH and Python inside the containers

The Ubuntu image is minimal: it has no SSH server and no Python. Ansible needs **both** (SSH to connect, Python to run its modules on the target).

```bash
for m in m1 m2; do
  docker exec "$m" bash -c "apt-get update && apt-get install -y openssh-server python3"
done
```

## Step 3: Set the root passwords

So we can log in over SSH, give `root` a password on each container:

```bash
docker exec m1 bash -c "echo 'root:rootpass' | chpasswd"
docker exec m2 bash -c "echo 'root:rootpass' | chpasswd"
```

> ⚠️ Weak passwords are fine for a throwaway lab. Never do this on real systems; use SSH keys instead.

## Step 4: Allow root + password login, then start SSH

Two settings in `/etc/ssh/sshd_config` must be right:

| Setting | Needed value | Why |
|---------|--------------|-----|
| `PasswordAuthentication` | `yes` | allow password logins |
| `PermitRootLogin` | `yes` | Ubuntu's default is `prohibit-password`, which **blocks root password logins** even if the password is correct |

```bash
for m in m1 m2; do
  docker exec "$m" bash -c "sed -i -E 's/^#?\s*PermitRootLogin.*/PermitRootLogin yes/; s/^#?\s*PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config"
  docker exec "$m" service ssh restart
done
```

Verify the effective settings on both machines:

```bash
docker exec m1 sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
docker exec m2 sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
```

Both should print `permitrootlogin yes` and `passwordauthentication yes`.

## Step 5: Get the container IP addresses

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' m1
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' m2
```

Expected output: `172.17.0.2` and `172.17.0.3`.

Quick manual SSH test from the host (type `yes` for the host key, then the password):

```bash
ssh root@172.17.0.2
```

## Step 6: Install Ansible on the host (control node)

Install the dependencies first. `sshpass` is required for Ansible to use SSH **passwords** (the `-k` flag):

```bash
sudo apt update
sudo apt install -y sshpass openssh-client curl python3
```

Then install Ansible using **one** of the two options below (don't mix them, or you may end up with two different `ansible` binaries on your PATH).

### Option A: apt

```bash
sudo apt install -y ansible
```

### Option B: uv

Install [uv](https://docs.astral.sh/uv/):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Restart your shell (or run `source ~/.bashrc`) so `~/.local/bin` is on your PATH, then:

```bash
uv tool install --with-executables-from ansible-core ansible
```

> `uv tool install ansible` alone does not expose the `ansible` commands, because the `ansible` package itself ships no executables; they come from `ansible-core`. The flag above fixes that. `uv tool install ansible-core` also works if you only need the core tools.

Check the installation:

```bash
ansible --version
```

## Step 7: Create the project files

Make a working directory for the lab:

```bash
mkdir ansible-lab && cd ansible-lab
```

### `hosts` (inventory)

```ini
[docker]
m1 ansible_host=172.17.0.2
m2 ansible_host=172.17.0.3

[docker:vars]
ansible_user=root
ansible_python_interpreter=/usr/bin/python3
```

### `ansible.cfg`

```ini
[defaults]
inventory = ./hosts
remote_user = root
host_key_checking = False
interpreter_python = auto_silent
retry_files_enabled = False
```

- `host_key_checking = False`: required for password SSH with `sshpass`; otherwise Ansible fails on the first connection because it can't answer the "trust this host?" prompt. Fine for a lab, not for production.
- Since `inventory = ./hosts` is set, `-i hosts` becomes optional, but it's still fine to pass it explicitly.

## Step 8: Test the connection

```bash
ansible docker -i hosts -m ping -k
```

Enter the root password (`rootpass`) when asked. Expected result:

```
m1 | SUCCESS => { ... "ping": "pong" }
m2 | SUCCESS => { ... "ping": "pong" }
```

`-k` (`--ask-pass`) makes Ansible prompt for the SSH password.

## Step 9: Write and run a playbook

### `playbook.yml`

```yaml
---
- name: Configure m1 and m2
  hosts: docker
  gather_facts: true

  tasks:
    - name: Update the apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install some packages
      ansible.builtin.apt:
        name:
          - curl
          - vim
          - htop
        state: present

    - name: Write a greeting file
      ansible.builtin.copy:
        dest: /root/hello.txt
        content: "Hello from {{ inventory_hostname }} ({{ ansible_default_ipv4.address }})\n"

    - name: Read the file back
      ansible.builtin.command: cat /root/hello.txt
      register: hello
      changed_when: false

    - name: Show the result
      ansible.builtin.debug:
        msg: "{{ hello.stdout }}"
```

### Run it

```bash
ansible-playbook playbook.yml -k
```

Run it a second time: the tasks report `ok` instead of `changed`. That is Ansible's **idempotency** at work.

> **Run Ansible from inside the lab directory.** Ansible looks for `ansible.cfg` in the **current directory** first (then `~/.ansible.cfg`, then `/etc/ansible/ansible.cfg`). If you run it from elsewhere, your `ansible.cfg` is ignored. The `hosts` and `playbook.yml` files can live elsewhere if you pass their paths, but keeping all three together in one directory is the simplest approach.

> Don't want to type the password every time? For this lab you can add `ansible_password=rootpass` under `[docker:vars]` in `hosts` and drop `-k`. In real projects use SSH keys and/or Ansible Vault instead.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| `Permission denied (publickey,password)` | Wrong password, or `PasswordAuthentication` / `PermitRootLogin` is not `yes` on that container. Re-check Step 4 and run `sshd -T`. |
| Settings look right in `sshd_config` but still don't apply | A file in `/etc/ssh/sshd_config.d/*.conf` overrides it. Run `docker exec m1 grep -r -E 'Password|RootLogin' /etc/ssh/sshd_config.d/`. |
| `Connection refused` | `sshd` isn't running. Run `docker exec m1 service ssh start`. **This is needed again after every `docker restart`.** |
| `to use the 'ssh' connection type with passwords, you must install the sshpass program` | `sudo apt install sshpass` on the host. |
| `Using a SSH password instead of a key is not possible because Host Key checking is enabled` | Set `host_key_checking = False` in `ansible.cfg` (and run from the directory containing it). |
| `/bin/sh: 1: /usr/bin/python3: not found` | Python isn't installed on the target. Re-run Step 2. |
| `Ignoring ansible.cfg because the current directory is world writable` | `chmod o-w .` in the lab directory. |
| IPs differ from `172.17.0.2/3` | Re-run Step 5 and update `hosts`. IPs can change if containers start in a different order. |
| `ansible: command not found` after uv install | Run `uv tool update-shell`, restart the shell, and check you used `--with-executables-from ansible-core`. |

## Clean up

```bash
docker rm -f m1 m2
```

## Security notes

This lab deliberately uses root login, a weak password and disabled host key checking to keep things simple. In real environments use non-root users with `sudo`, SSH key authentication, host key verification and Ansible Vault for secrets.
