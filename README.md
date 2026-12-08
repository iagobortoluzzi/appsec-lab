# AppSec Vulnerable Lab

Ambiente local modularizado com Docker Compose (`profiles`) para treino prático de segurança em aplicações web e GraphQL. Todas as aplicações rodam vinculadas exclusivamente a `127.0.0.1` em portas altas para evitar conflitos com proxies e serviços locais.

## Alvos

* **OWASP Juice Shop** (`juice`): `http://127.0.0.1:13000`
* **DVWA** (`dvwa`): `http://127.0.0.1:18081` — login `admin` / `password` (clicar em *Create / Reset Database* no 1º acesso)
* **OWASP WebGoat** (`webgoat`): `http://127.0.0.1:18082/WebGoat` — criar usuário local na tela inicial
* **DVGA** (`dvga`): `http://127.0.0.1:15013` — ambiente GraphQL (acesso direto sem login)

### Expansão Futura
* **OWASP crAPI:** Planejado para adição futura em ambiente isolado para treino de APIs REST modernas (*OWASP API Security Top 10*).

## Como Usar

```bash
# Subir um alvo específico (juice, dvwa, webgoat ou dvga)
docker compose --profile juice up -d

# Derrubar o alvo
docker compose --profile juice down

# Resetar estado e volumes do alvo
docker compose --profile juice down -v
```
