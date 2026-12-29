<img src="assets/banner.svg" width="100%" alt="Spring and PostgreSQL with Ansible: from a control machine, one playbook sets up the database server and another builds the Spring Boot app, runs it with systemd and puts nginx in front, with the database password kept in Ansible Vault">

<p align="center">
  <br>
  <img src="https://img.shields.io/badge/Ansible-playbooks-0a0d1f?style=flat-square&logo=ansible&logoColor=white&labelColor=0a0d1f&color=6366f1" alt="Ansible playbooks">
  <img src="https://img.shields.io/badge/Spring_Boot-Java_21-0a0d1f?style=flat-square&logo=springboot&logoColor=6db33f&labelColor=0a0d1f&color=34d399" alt="Spring Boot on Java 21">
  <img src="https://img.shields.io/badge/PostgreSQL-16-0a0d1f?style=flat-square&logo=postgresql&logoColor=4169e1&labelColor=0a0d1f&color=818cf8" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/target-Ubuntu_24.04-0a0d1f?style=flat-square&logo=ubuntu&logoColor=e95420&labelColor=0a0d1f&color=22d3ee" alt="Ubuntu 24.04">
</p>

<p align="center">
  <a href="#the-playbooks"><b>The playbooks</b></a>
  &nbsp;&middot;&nbsp;
  <a href="#getting-started">Getting started</a>
  &nbsp;&middot;&nbsp;
  <a href="#configuration">Configuration</a>
  &nbsp;&middot;&nbsp;
  <a href="#security">Security</a>
</p>

<br>

Ansible playbooks that turn a fresh Ubuntu server into a running web application: PostgreSQL for the data, a Spring Boot app built from source and run as a systemd service, and nginx in front of it on port 80. Every step is written down as code, so running the same command again gives the same server, and a new server is one command away.

The application deployed is [rentEstate](https://github.com/IoulianosPolyzos/rentEstate), a Spring Boot project. Any Spring Boot app with a Maven wrapper works by changing two variables.

<br>

## The playbooks

```mermaid
flowchart LR
    C["Control machine<br/>hosts.yaml, group_vars,<br/>encrypted vault"]
    C -->|postgres.yaml| D[("Database server<br/>PostgreSQL 16")]
    C -->|spring.yaml| A["App server<br/>Spring Boot on systemd<br/>nginx :80 → :8081"]
    A -->|JDBC :5432| D
```

| Playbook | Runs on | What it does |
|---|---|---|
| [`postgres.yaml`](playbook/postgres.yaml) | `dbservers` | Installs PostgreSQL, sets who may connect, and creates the app's user and database |
| [`spring.yaml`](playbook/spring.yaml) | `appservers` | Installs Java 21, clones and builds the app, writes its database settings, runs it as the `spring` systemd service, and puts nginx in front as a reverse proxy |
| [`spring-docker.yaml`](playbook/spring-docker.yaml) | `appservers` | The same app with Docker Compose instead: installs Docker if it's missing, then builds and starts the project's containers |
| [`install_nginx.yaml`](playbook/install_nginx.yaml) | all hosts | A minimal example: installs nginx and serves a static page |
| [`hostvars_and_facts.yml`](playbook/hostvars_and_facts.yml) | all hosts | Prints every variable and fact Ansible knows about each host, for debugging |

A few things they do to stay safe to re-run:

- **Changes trigger restarts, not every run.** nginx and PostgreSQL restart through handlers, only when their configuration actually changed.
- **The build heals itself.** If the Maven wrapper's checksum is out of date, `spring.yaml` fetches the right one, fixes the wrapper and builds again.
- **Docker only when needed.** `spring-docker.yaml` checks for Docker and Compose v2 first, and installs them from Docker's own repository only if they're missing.
- **Secrets stay out of the logs.** Tasks that handle the database password run with `no_log`.

<br>

## Getting started

You need **Ansible** (ansible-core 2.15 or newer) on your own machine, and SSH access with `sudo` to one or more **Ubuntu 24.04** servers.

**1. Install the collections** the playbooks use:

```bash
ansible-galaxy collection install -r requirements.yml
```

**2. Point the inventory at your servers.** In [`hosts.yaml`](hosts.yaml), `ansible_host` is the server's address or an alias from your `~/.ssh/config`, and `ansible_user` the account to log in with. Here one server plays both roles:

```yaml
appservers:
  hosts:
    devopsvm-app:
      ansible_host: az-devops
      ansible_user: azureuser

dbservers:
  hosts:
    devopsvm-db:
      ansible_host: az-devops
      ansible_user: azureuser
```

**3. Create the vault** with the database password, encrypted so it can't be read without your vault password:

```bash
cp vault.example.yaml group_vars/all/vault.yaml
# edit group_vars/all/vault.yaml and set a strong password
ansible-vault encrypt group_vars/all/vault.yaml
```

**4. Run the playbooks**, database first, from the repository folder. [`ansible.cfg`](ansible.cfg) already points at `hosts.yaml`:

```bash
ansible-playbook playbook/postgres.yaml --ask-vault-pass
ansible-playbook playbook/spring.yaml --ask-vault-pass
```

The app is then on `http://<your server>/`, through nginx.

> [!TIP]
> Add `--check --diff` to see what a playbook would change without changing anything, or `--tags edit` to run only the PostgreSQL configuration steps.

<br>

## Configuration

Settings live in `group_vars/` (for a whole group of hosts) and `host_vars/` (for one host).

| Variable | Default | Where | What it sets |
|---|---|---|---|
| `db.name`, `db.user` | `mydb`, `myuser` | [`group_vars/all/main.yaml`](group_vars/all/main.yaml) | The app's database and its owner |
| `db.password` | from the vault | `group_vars/all/vault.yaml` | The database password, as `vault_db_password` |
| `db.host`, `db.port` | `localhost`, `5432` | `group_vars/all/main.yaml` | Where the app finds PostgreSQL |
| `app_repo`, `branch` | rentEstate, `main` | [`group_vars/appservers.yaml`](group_vars/appservers.yaml) | The Spring Boot project to deploy |
| `app_port` | `8081` | `group_vars/appservers.yaml` | The port the app listens on, behind nginx |
| `app.env` | port and database settings | `group_vars/appservers.yaml` | Lines written to the app's `application.properties` |
| `service.execstart` | `java -jar …/rentEstate-0.0.1-SNAPSHOT.jar` | [`host_vars/devopsvm-app.yaml`](host_vars/devopsvm-app.yaml) | How systemd starts the app |
| `postgres_version` | `16` | [`group_vars/dbservers.yaml`](group_vars/dbservers.yaml) | Used in PostgreSQL's config path |
| `db_listen_addresses` | `localhost` | `group_vars/dbservers.yaml` | Where PostgreSQL listens |
| `db_allowed_cidr` | `127.0.0.1/32` | `group_vars/dbservers.yaml` | Who may log in to the app's database with a password |

The app also reads optional extra environment variables from `~/.envfile` on the app server, if that file exists.

<br>

## Security

- **The database password is encrypted.** It lives only in `group_vars/all/vault.yaml`, encrypted with Ansible Vault, and the playbooks ask for the vault password when they run. The unencrypted file is in `.gitignore`, so it can't be committed by accident.
- **The database isn't on the internet.** By default PostgreSQL listens on `localhost` only, and accepts password logins only for the app's own user and database.
- **Running the app on another machine?** Set `db_listen_addresses: '*'`, set `db_allowed_cidr` to the app server's address alone (for example `10.0.0.5/32`), set `db.host` to the database server's address, and allow port 5432 from the app server only in your cloud firewall.

<details>
<summary><b>Project layout</b></summary>
<br>

```
ansible.cfg                 points Ansible at hosts.yaml
hosts.yaml                  the inventory: which servers are app and database servers
requirements.yml            the Ansible collections to install
vault.example.yaml          template for the encrypted vault
group_vars/
  all/main.yaml             database settings shared by every host
  appservers.yaml           the app: repository, port, application.properties
  dbservers.yaml            PostgreSQL version and access rules
host_vars/
  devopsvm-app.yaml         how systemd runs the app on this host
playbook/
  postgres.yaml             PostgreSQL
  spring.yaml               Spring Boot with systemd and nginx
  spring-docker.yaml        Spring Boot with Docker Compose
  install_nginx.yaml        nginx serving a static page
  hostvars_and_facts.yml    print variables and facts
  tasks/install_docker.yaml Docker from Docker's repository, used by spring-docker.yaml
files/
  spring.service.j2         the systemd unit for the app
  nginx.http.j2             nginx as a reverse proxy to the app
  nginx.vue.j2              nginx serving a Vue frontend and proxying its API calls
  index.html                the page install_nginx.yaml serves
assets/                     the banner of this README
```

`allow_world_readable_tmpfiles` in `ansible.cfg` lets Ansible run tasks as the `postgres` user, which needs to read the temporary files Ansible uploads.

</details>

<br>

<p align="center">
  <sub>Made by <a href="https://github.com/kotsarakos"><b>Konstantinos Kotsaras</b></a> · <a href="https://kotsaras.dev">kotsaras.dev</a></sub>
</p>
