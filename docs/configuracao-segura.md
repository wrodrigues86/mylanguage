# Configuração segura do MyLingua

### Docker Compose e Portainer

Para executar com `docker compose` localmente, copie `backend/.env.example`
para `backend/.env`, preencha as variáveis vazias e rode:

```bash
docker compose --env-file backend/.env up -d --build
```

O frontend fica disponível em http://localhost:8081 e o banco SQLite usa o
volume nomeado `mylingua-data`.

No Portainer, use o repositório da stack e configure as variáveis
`JWT_SECRET`, `ADMIN_NAME`, `ADMIN_EMAIL` e `ADMIN_PASSWORD`
nas configurações de ambiente da stack. O Compose passa essas variáveis
para o backend. Não é necessário versionar `backend/.env`.

- Gere um segredo JWT aleatório e exclusivo (mínimo de 24 caracteres), por exemplo com `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.
- Use uma senha administrativa exclusiva de pelo menos 24 caracteres e um e-mail válido.
- Nunca use valores de exemplo como credenciais nem versione arquivos `.env`.
- Se credenciais já foram publicadas no Git, troque-as antes de reutilizar a aplicação. Remover o arquivo em um novo commit não apaga o histórico.
- Antes de alterar uma instalação existente, faça backup do banco. A troca de `JWT_SECRET` invalida sessões e pode exigir configurar novamente a chave da OpenAI; a troca da senha administrativa será aplicada pelo backend na inicialização.

Para desenvolvimento local, use `backend/.env.example` como modelo para `backend/.env`, preencha as variáveis vazias e siga as instruções de execução do README.
