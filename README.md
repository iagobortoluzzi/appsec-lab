# AppSec Vulnerable Lab

Ambiente local modularizado com Docker Compose (`profiles`) para treino prático de segurança em aplicações web. Todas as aplicações rodam vinculadas exclusivamente a `127.0.0.1`.

## Alvos

* **OWASP Juice Shop** (`juice`): `http://127.0.0.1:3000`
* **DVWA** (`dvwa`): `http://127.0.0.1:8081` — login `admin` / `password` (clicar em *Create / Reset Database* no 1º acesso)
* **OWASP WebGoat** (`webgoat`): `http://127.0.0.1:8082/WebGoat` — criar usuário local na tela inicial

## Como Usar

```bash
# Subir um alvo específico
docker compose --profile juice up -d

# Derrubar o alvo
docker compose --profile juice down

# Resetar estado e volumes do alvo
docker compose --profile juice down -v
```
