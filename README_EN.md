# bc-ssh — SSH Bootcamp, Zero to Advanced

A **14-week**, **12 h/week** (168 h) self-paced bootcamp on **SSH** with OpenSSH 9.6+. You start without ever having used SSH and finish operating secure infrastructure access: keys, agents and FIDO2, client configuration, file transfer, server hardening, tunnels, bastion hosts, SSH certificates, 2FA, auditing and automation.

All content is in **Spanish**. Everything runs in a **Docker lab** (`compose.yaml`) with real SSH servers: `client`, `server`, `bastion` and `interno` (reachable only through `bastion`).

```bash
git clone https://github.com/ergrato-dev/bc-ssh.git
cd bc-ssh
docker compose up -d --build
docker compose run --rm client
```

- Week index and status: [bootcamp/README.md](bootcamp/README.md)
- Lab setup: [docs/setup-entorno.md](docs/setup-entorno.md)
- Autograding: `./scripts/verificar-semana.sh NN` ([docs/autograding.md](docs/autograding.md))
- Running project, `ssh-infra-kit`: [docs/proyecto-hilo-conductor.md](docs/proyecto-hilo-conductor.md)

License: [CC BY-NC-SA 4.0](LICENSE).

<!-- uso-ia:inicio -->
## 🤖 AI Use and Academic Integrity

> [!IMPORTANT]
> **You may use AI, but you must disclose and cite it.** Every submission includes a `USO-IA.md` file,
> even if you did not use AI. Submissions without it are not graded. Concealing AI use is treated as
> plagiarism.

- 📜 [AI use policy](docs/uso-de-ia.md) (in Spanish): what to disclose, how to cite it and how it affects grading.
- 📝 [`USO-IA.md` template](docs/plantillas/USO-IA.md) (in Spanish): copy it into every submission.

This material was developed with the assistance of generative AI. The commit history records the participation of Claude (Anthropic). The bootcamp author is responsible for its content.
<!-- uso-ia:fin -->
