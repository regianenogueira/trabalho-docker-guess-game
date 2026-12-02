# Guess Game com Docker Compose

Jogo de adivinhar a senha (React + Flask + Postgres) rodando com Docker Compose, com NGINX na frente e 3 réplicas do backend.

Trabalho prático da Unidade 1 (Docker) da pós-graduação.

## Repositório

https://github.com/regianenogueira/trabalho-docker-guess-game

## URL de acesso

http://localhost:8080

## Arquitetura

```
Navegador -> web (NGINX + React, porta 8080)
                 |  frontend-net
                 v
             backend x3 (Flask, :5000)
                 |  backend-net
                 v
             db (Postgres) --- volume pgdata
```

- 3 serviços (web, backend, db), 2 redes e 1 volume.
- Só a porta 8080 é publicada. Backend e banco não dá para acessar de fora (testei: `curl localhost:5000/health` dá "Connection refused").

## Como instalar e rodar

Usei Docker 29.10.0 e Docker Compose v5.8.0 (comando `docker compose`), no WSL2.

    git clone https://github.com/regianenogueira/trabalho-docker-guess-game.git
    cd trabalho-docker-guess-game
    docker compose up -d --build
    # abrir http://localhost:8080

Para parar: `docker compose down` (os dados continuam). `docker compose down -v` apaga o volume também.

As versões e a senha do banco ficam no `.env`.

## Decisões de design

- **Proxy reverso (NGINX):** uma porta só, esconde backend e banco e permite balancear as réplicas.
- **Balanceamento de carga:** o backend sobe com 3 réplicas (`deploy.replicas: 3`) e o `nginx.conf` tem um `upstream` apontando para `backend:5000`, que é o nome do serviço no Compose. O DNS do Docker devolve o IP das 3 réplicas para esse nome e o NGINX distribui as requisições entre elas (round-robin, que é o padrão dele). Não precisei listar cada réplica na mão. A limitação disso está em Limitações.
- **Configuração do NGINX:** o `nginx/nginx.conf` é montado no container `web` como `default.conf`. Ele serve o React em `/` e manda `/create`, `/guess` e `/health` para o backend. O `frontend/default.conf` que veio com o projeto não é usado, porque o Dockerfile não copia esse arquivo e o do `nginx/` vale no lugar dele.
- **Duas redes:** o db só é alcançado pelo backend. O NGINX não chega nele.
- **Volume nomeado `pgdata`:** os dados sobrevivem quando o container é removido.
- **`restart: unless-stopped`:** reinicia depois de falha, mas respeita quando eu paro de propósito. Ver a observação sobre `docker kill` nos testes.
- **Multi-stage no frontend:** a imagem final tem só NGINX e os arquivos estáticos. `node:18` ocupa 1.58 GB e `guess-frontend` 74.9 MB (cerca de 21 vezes menor).
- **Build arg `REACT_APP_BACKEND_URL`:** o React grava a URL na hora do build, então é preciso reconstruir a imagem para mudar.
- **healthcheck + `depends_on: service_healthy`:** o backend só sobe depois que o banco está pronto.
- **DNS do NGINX:** o upstream é resolvido uma vez, quando o NGINX inicia (ver Limitações).

## Como atualizar

| Componente | Variável (.env) | Comando |
|---|---|---|
| Postgres | POSTGRES_VERSION | `docker compose pull db && docker compose up -d` |
| NGINX | NGINX_VERSION | `docker compose up -d --build web` |
| Backend | BACKEND_VERSION | `docker compose up -d --build backend` |
| Frontend | FRONTEND_VERSION | `docker compose up -d --build web` |

Teste que fiz: troquei `POSTGRES_VERSION` de 16 para 16.4, rodei `pull` e `up -d`. Só o container do db foi recriado (backend e web continuaram "Running") e os 10 jogos que estavam na tabela `game` continuaram lá. Depois voltei para 16 e também deu certo.

## Testes realizados

**1. Persistência.** Criei o jogo `BdmQ4fSS` antes de recriar o db e ele continuou na tabela depois (`SELECT * FROM game` no psql), tanto na troca para 16.4 quanto no rollback.
**2. Balanceamento.** Mandei 9 requisições para `/health` e olhei o log do backend, filtrando o IP do NGINX (172.19.0.5) para tirar os healthchecks:

```
backend-1: 2 requisições
backend-2: 2 requisições
backend-3: 5 requisições
```

Não deu 3/3/3 certinho (provavelmente misturei requisições de segundos vizinhos no filtro de tempo), mas as três réplicas receberam tráfego.

**3. Falhas.**

| # | Comando | O que aconteceu |
|---|---|---|
| 1 | `docker kill` em um backend | O container ficou `Exited (137)` e **não reiniciou sozinho**. Ver observação abaixo. |
| 2 | `docker compose kill web` | Mesma coisa: ficou parado e o site saiu do ar até eu subir com `docker compose up -d`. |
| 3 | `docker compose kill db` | Também não voltou sozinho. Subi com `up -d`. Os backends antigos passaram a dar 500 em `/create` até eu rodar `docker compose restart backend`. |
| 4 | `docker compose stop backend` | Os 3 ficaram parados e não voltaram sozinhos, como esperado. `/health` não respondeu. `docker compose start backend` resolveu. |
| 5 | `sudo kill -9` no processo do `backend-1`, pelo PID do host (queda real, sem passar pelo Docker) | **Reiniciou sozinho.** O PID mudou de 195167 para 265519, o `RestartCount` foi de 0 para 1 e o container voltou `Up 12 seconds (healthy)` depois de 15 s. Os outros dois backends não foram afetados e `/health` respondeu 200. |

Observação: apesar do `restart: unless-stopped`, o `docker kill` e o `docker compose kill` não reiniciaram os containers no Docker 29.10.0. Minha hipótese é que o Docker trata o `kill` pedido pelo usuário como parada manual, mas não confirmei. Por isso os testes 1 a 3 não mostram o reinício automático. Para testar uma queda de verdade, fiz o teste 5, matando o processo pelo host, e aí o `restart: unless-stopped` funcionou. Testei o reinício só no backend, não repeti no `db` nem no `web`.
**4. Atualização do Postgres.**

Antes: `postgres:16`, 5 containers. Depois de editar o `.env` e rodar `pull` + `up -d`: só `atividade-02-db-1` foi recriado, agora com `postgres:16.4`. Os outros 4 ficaram como estavam. Ao abrir o banco na 16.4 apareceu um aviso de `collation version mismatch` (2.41 contra 2.36). Isso acontece porque a tag `16` já é mais nova que a `16.4`, então na prática foi um downgrade. Os dados abriram normalmente.

## Limitações

- Se eu reduzo as réplicas (`--scale backend=2`) sem reiniciar o web, o NGINX pode continuar mandando para o IP antigo. No meu teste isso **não** deu 502 (12 requisições, todas 200), mas a causa existe: o NGINX só resolve o nome uma vez. Mitigação: `docker compose restart web`.
- O backend não reconecta quando o banco cai ou é recriado. Depois disso `/create` devolve 500 até reiniciar o backend (`docker compose restart backend`). Aconteceu no teste 3 de falhas e de novo ao recriar o db na atualização.
- Trocar a versão major do Postgres (16 para 17) exige dump e restore, porque o formato dos dados muda.
- A senha fica em texto no `.env` (só para este trabalho da pós).
- Existe um NGINX só, então ele é um ponto único de falha.

## Referências

- Jogo demo usado (código não alterado): https://github.com/fams/guess_game
